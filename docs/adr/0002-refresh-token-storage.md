# ADR-002: Store refresh tokens in PostgreSQL

- Status: Accepted
- Date: 2026-12-16

## Context

GATEKEEPER requires refresh-token rotation, family-based reuse detection,
logout through family revocation, and the ability to close all sessions
belonging to a user.

The storage must support:

- Looking up a token by its hash.
- Atomically marking a token as consumed and inserting its replacement.
- Advancing the family's idle expiration on each successful rotation.
- Revoking all tokens in a family.
- Revoking all refresh token families belonging to a user.
- Preserving consumed-token records so reuse can be associated with a family.

Each family has two independent lifetime limits stored in
`refresh_token_families`:

- `absolute_expires_at`: set once at family creation and never extended.
  Bounds the total lifetime of a session regardless of activity.
- `idle_expires_at`: advanced after every successful refresh, capped by
  `absolute_expires_at`. Terminates sessions that go inactive.

Each `refresh_tokens` row holds only `family_id`, `token_hash`, `used_at`,
and `created_at`. There is no per-token expiration column and no per-token
revocation column.

Expiration is excluded because the family is the sole source of truth for
session validity. Adding a per-token expiration column would create two
sources of truth that can disagree; without an explicit tiebreaker rule,
any disagreement produces an undefined result. The family's
`idle_expires_at` and `absolute_expires_at` already cover all expiration
requirements. Note: short-lived timeouts such as 15 minutes belong to the
JWT access token, not to the refresh token.

Revocation is excluded because, in the MVP, revocation always operates at
the family level via `refresh_token_families.revoked_at`. There is no case
in which a single token is revoked without revoking its family.

Losing all refresh-token state would prevent affected users from renewing
their sessions. Already-issued access tokens would remain valid until
expiration, but users would eventually need to authenticate again.

Losing only consumed-token history is also a security concern: the server
could reject an unknown token but would no longer know which family to
revoke when that token is replayed. Restoring older state could also
restore a token's previous unconsumed status.

Refresh tokens are expected to live substantially longer than authorization
codes, potentially days or weeks rather than seconds or minutes. Exact
lifetimes remain to be defined. Keeping tokens and reuse-detection history
for longer periods increases the storage required, including Redis memory
if Redis is selected.

## Decision

Use PostgreSQL as the sole source of truth for refresh-token state,
storing token hashes rather than raw tokens. Do not add a Redis read
cache for refresh tokens at this stage.

Perform token rotation in a database transaction with concurrency control
so the same token cannot successfully produce multiple replacements.
Coordinate rotation with family and user-wide revocation so concurrent
requests cannot bypass a completed revocation.

Bound every session with both an absolute lifetime and a sliding idle
timeout, stored in `refresh_token_families`. Exact durations are to be
defined before implementation.

Retain consumed-token records while they are needed to detect reuse against
a family that can still renew a session. Define cleanup eligibility from
the family's lifecycle, not solely from an individual token's age.

## Alternatives considered

### 1. PostgreSQL — selected

The model supports indexed hash lookup and queries by `family_id` and
`user_id`. Transactions can group the consumed-token update, the replacement
insertion, and the family's idle expiration update into one atomic operation.

PostgreSQL provides persistent storage and fits the existing relational
model without requiring manually maintained membership structures for each
family and user.

This choice still requires correct transaction boundaries, concurrency
control, durable storage configuration, backups, and recovery procedures.
A transaction alone does not prevent every concurrency error or data-loss
scenario.

### 2. Redis

Redis provides native TTLs, fast key lookup, and atomic execution mechanisms
that could support rotation.

However, family and user-wide revocation would require additional lookup
structures, such as a Set per family and a Set per user, or another explicit
revocation design. Token creation, rotation, expiration, and cleanup would
need to keep those structures consistent. Expiring a token key does not
automatically remove its membership from a separate Set.

Consumed-token history could not simply disappear at rotation or at the
original token's age while its family remains active. That would remove
information required for family-based reuse detection.

Redis can persist data through RDB snapshots or AOF. However, durability
depends on configuration: snapshots can lose changes since the last
snapshot, and AOF synchronization policies trade write cost against the
potential loss of recent writes.

Rejected because this design adds memory, persistence, and consistency
management for long-lived security state without a demonstrated need
to move it out of PostgreSQL.

### 3. PostgreSQL with a Redis read cache

PostgreSQL would remain authoritative, while Redis would cache token
records.

However, every successful refresh changes state. The application must
still perform an authoritative database operation to prevent reuse.
A cached "unconsumed" or "not revoked" value cannot safely authorize
rotation by itself.

Rejected because cache invalidation and stale-state handling would add
complexity without a measured benefit for this write-oriented workflow.

## Consequences

### Positive

- Refresh-token state is independent of Redis state loss.
- Indexed queries support token lookup, family revocation, and user-wide
  session revocation.
- Transactions support all-or-nothing rotation.
- Retained consumed-token records allow replayed tokens to be associated
  with their families.
- The implementation avoids cross-store cache consistency for refresh tokens.
- Both lifetime limits are stored in one row per family. Revoking a session
  requires updating a single `revoked_at` column.
- No per-token expiration column eliminates a second source of truth for
  session validity.

### Negative

- Every successful refresh performs three writes in one transaction: mark
  the old token consumed, insert the replacement, and advance the family's
  `idle_expires_at`. This is a known cost on the highest-traffic table.
  Measure write throughput and latency in Phase 5 before optimising.
- Consumed, revoked, and expired rows accumulate. Cleanup jobs and an
  explicit retention policy are required.
- Cleanup must preserve history needed for reuse detection; deleting every
  individually old token immediately would not be a safe default.
- PostgreSQL has no automatic per-row TTL for these tables. Expiration must
  be checked during validation even before cleanup removes a row.
- The MVP uses strict rotation without a grace period. If a client does not
  receive the rotation response and retries with the same token, the server
  sees a consumed token and revokes the family. The user must re-authenticate.
  This is a known false-positive risk accepted for the MVP.
- Concurrent rotation and revocation require careful implementation and
  tests. An `UPDATE` that affects zero rows indicates either reuse detection
  or a lost race against a concurrent legitimate request; these two cases
  must be distinguished explicitly. The concurrency strategy is chosen in
  Phase 3.
- If PostgreSQL is unavailable, refresh requests fail closed with a
  temporary service error. Already-issued access tokens can still be
  validated locally until expiration.
- Backups and recovery must account for security-state rollback. Restoring
  older data must not silently make previously consumed or revoked tokens
  usable again.
- In Phase 5, measure refresh latency, write throughput, table growth,
  and cleanup cost. Evaluate expiration indexes using those measurements
  rather than adding them by default.

### Client guidance

Clients should use a single-flight refresh strategy: if a refresh request
is already in flight, additional callers wait for its result rather than
issuing a parallel request. Browser clients should coordinate across tabs
where applicable.

This reduces the probability of a legitimate concurrent reuse event without
weakening server-side detection. It does not eliminate failures caused by a
lost rotation response, but it limits the scenario to genuine network
failures rather than client-side concurrency.

VAULT and any other service that consumes GATEKEEPER tokens should implement
this pattern before integrating with the token refresh endpoint.

## References

- [RFC 9700 — Best Current Practice for OAuth 2.0 Security, Section 4.14](https://datatracker.ietf.org/doc/html/rfc9700)
- [Redis persistence — RDB and AOF](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)