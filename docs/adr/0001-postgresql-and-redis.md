# ADR-001: Use PostgreSQL for durable data and Redis for short-lived security state

- Status: Accepted
- Date: 2026-12-16

## Context

GATEKEEPER centralizes authentication and authorization for client applications.
The ROADMAP favors SQL when the domain has strong relationships and requires
transactions. Our model uses foreign keys, `ON DELETE RESTRICT`, and composite
primary keys to prevent orphaned references, unsafe deletions, and duplicate
role or permission assignments.

The Phase 0 vision requires a stateless API, login p95 below 300 ms, and JWT
validation with JWKS without a database lookup. Login and registration need
shared rate-limit counters in MVP-1. The OAuth flow in MVP-2 needs short-lived,
single-use authorization codes. Rate-limit counters can receive a write on
each applicable request; authorization codes are written at issuance and
consumed at redemption. The expected write rate has not been measured.

## Decision

Use PostgreSQL for users, roles, permissions, their assignments, and OAuth
client registrations. Use Redis for shared rate-limit counters and short-lived
authorization codes, with TTLs and atomic operations for counter updates
and single-use redemption.

Configure Redis with `maxmemory-policy noeviction` so memory pressure does not
discard active rate-limit counters or unexpired authorization codes. If Redis
rejects a required operation at the memory limit, the affected request fails
closed with a temporary service error.

Refresh-token storage is out of scope and will be evaluated in a separate ADR.

## Alternatives considered

### PostgreSQL only

PostgreSQL could store counters and codes using transactions, expiration
timestamps, and periodic cleanup. This would simplify deployment and
operations. We chose Redis instead to keep frequent, short-lived writes out
of the primary database and use built-in key expiration. This is a workload
separation decision, not a claim that PostgreSQL cannot meet our load.

### MongoDB as the primary store

MongoDB supports multi-document transactions and compound unique indexes,
so it could prevent duplicate assignments. It can also represent relationships
through references or embedded documents. However, references across
collections do not provide database-enforced foreign keys or `ON DELETE
RESTRICT`. We rejected it because those guarantees would require application
logic or a redesign of the data model.

## Consequences

### Positive

- PostgreSQL enforces relational integrity for users, roles, permissions,
  and their assignments through foreign keys, composite primary keys,
  and explicit deletion rules.
- Redis shares rate limits and authorization codes across API instances
  without storing state in the API processes. TTLs expire counters and
  unused codes without a separate cleanup job for those keys.
- Clients can continue to validate unexpired JWTs locally using cached JWKS,
  without querying either data store, as long as they have the required
  signing key.

### Negative

- We operate two data services. Docker Compose needs both services, connection
  configuration, and health checks. Deployment adds credentials, monitoring,
  and recovery procedures for each store.
- A free deployment must accommodate both services. Provider limits and
  availability must be checked before choosing where to deploy.
- If Redis is unavailable, login and registration fail closed rather than
  bypassing rate limits, and OAuth code issuance and redemption return a
  temporary service error. Operations that do not depend on Redis can continue
  if their own dependencies are healthy.
- Losing Redis state can reset rate-limit counters and invalidate outstanding
  authorization codes, requiring affected users to restart authorization.
- Redis and PostgreSQL do not share a transaction. If a code is consumed
  but token issuance fails, the code remains consumed and the client must
  restart authorization rather than reuse it.
- Redis adds a network dependency to login. In Phase 5, measure end-to-end
  login p95 under representative load, including the Redis check and
  Argon2id verification, against the 300 ms target.
- In Phase 6, verify that the selected Redis provider and plan support
  `maxmemory-policy noeviction` before committing to the deployment.