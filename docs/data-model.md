# Data model

## ERD

```mermaid
erDiagram
  users {
    uuid id PK
    citext email UK "case-insensitive unique"
    text password_hash "Argon2id, never the plain password"
    timestamptz created_at
    timestamptz updated_at
  }

  roles {
    uuid id PK
    text name UK "e.g. admin, editor, viewer"
    text description
    timestamptz created_at
  }

  permissions {
    uuid id PK
    text name UK "resource:action, e.g. users:read"
    text description
    timestamptz created_at
  }

  user_roles {
    uuid user_id PK, FK "composite PK (user_id, role_id)"
    uuid role_id PK, FK "composite PK (user_id, role_id)"
    uuid assigned_by FK "admin who assigned it, nullable"
    timestamptz assigned_at
  }

  role_permissions {
    uuid role_id PK, FK "composite PK (role_id, permission_id)"
    uuid permission_id PK, FK "composite PK (role_id, permission_id)"
  }

  refresh_token_families {
    uuid id PK
    uuid user_id FK "owner of the family, required"
    timestamptz created_at
    timestamptz absolute_expires_at "fixed at creation, never extended"
    timestamptz idle_expires_at "advanced on successful refresh, capped by absolute expiry"
    timestamptz revoked_at "nullable, revokes the whole family"
  }

  refresh_tokens {
    uuid id PK
    uuid family_id FK "references refresh_token_families.id, required"
    text token_hash UK "SHA-256 of the token, never the raw token"
    timestamptz used_at "NULL = not consumed"
    timestamptz created_at
  }

  users ||--o{ user_roles : "has role assignments"
  roles ||--o{ user_roles : "appears in user assignments"
  roles ||--o{ role_permissions : "has permission assignments"
  permissions ||--o{ role_permissions : "appears in role assignments"
  users ||..o{ refresh_token_families : "owns"
  refresh_token_families ||..o{ refresh_tokens : "contains"
  users |o..o{ user_roles : "assigned"
```

## ON DELETE rules

| FK | Rule | Reason |
|---|---|---|
| `user_roles.user_id -> users` | CASCADE | Removing a user makes their role assignments meaningless. |
| `user_roles.role_id -> roles` | RESTRICT | A role with active users cannot be deleted; the database forces reassignment first. |
| `user_roles.assigned_by -> users` | SET NULL | Removing the admin preserves the assignment but loses the record of who made it. |
| `role_permissions.role_id -> roles` | CASCADE | A deleted role no longer needs its permission assignments. |
| `role_permissions.permission_id -> permissions` | RESTRICT | Deleting an in-use permission would silently change access. |
| `refresh_token_families.user_id -> users.id` | CASCADE | Removing a user removes all their families. |
| `refresh_tokens.family_id -> refresh_token_families.id` | CASCADE | Removing a family removes all its tokens and their history. |

Revocation is not deletion. Logout sets `refresh_token_families.revoked_at`.
Physical deletion is left to cleanup once a family is eligible, or when
its owning user is removed.

## Indexes

PostgreSQL creates indexes for primary keys and unique constraints automatically,
but not for foreign key columns.

```sql
-- Families: locate all sessions for a user to revoke them.
CREATE INDEX idx_refresh_token_families_user_id
  ON refresh_token_families (user_id);

-- Tokens: locate the full token history of a family.
CREATE INDEX idx_refresh_tokens_family_id
  ON refresh_tokens (family_id);

-- Junction tables: cover the second column of each composite primary key.
CREATE INDEX idx_user_roles_role_id
  ON user_roles (role_id);

CREATE INDEX idx_role_permissions_permission_id
  ON role_permissions (permission_id);
```

- `token_hash` is already indexed as a `UNIQUE` constraint.
- The composite primary key `(user_id, role_id)` is efficient for queries filtering
  by `user_id` or both columns. It does not replace a dedicated index for
  queries by `role_id` alone. The added index on `role_id` also supports
  the `RESTRICT` check when deleting a role.
- The same reasoning applies to `role_permissions` and `permission_id`.
- Token ownership is derived through the family; `refresh_tokens` does not
  duplicate `user_id`.
- Revoking a family updates its `revoked_at`; individual token rows are not
  touched. Each refresh must check the family's state.
- Expiration indexes are deferred to Phase 5 measurement.

## Token validity

A token is considered usable if and only if all four conditions hold:

1. `refresh_tokens.used_at IS NULL` — the token has not been consumed yet.
2. `refresh_token_families.revoked_at IS NULL` — the family has not been revoked.
3. `refresh_token_families.absolute_expires_at > now()` — the absolute session
   limit has not been reached.
4. `refresh_token_families.idle_expires_at > now()` — the session has not been
   idle past its inactivity limit.

**Why there is no `expires_at` column on `refresh_tokens`:**
The family is the sole source of truth for expiration. Adding a per-token
expiration column would create two sources of truth that can disagree; without
an explicit tiebreaker rule, any disagreement produces an undefined result.
The family's `idle_expires_at` and `absolute_expires_at` already cover all
expiration requirements, so a redundant column on the token would add bug
surface without adding information.

Note: short-lived timeouts such as 15 minutes belong to the JWT access token,
not to the refresh token. The refresh token has no expiration window of its own;
its validity is determined entirely by the family's limits.

Each successful refresh performs exactly three writes in a single transaction:

1. `UPDATE refresh_tokens SET used_at = now() WHERE id = $old`
2. `INSERT INTO refresh_tokens (family_id, token_hash, used_at, created_at) ...`
3. `UPDATE refresh_token_families SET idle_expires_at = now() + $idle_duration WHERE id = $family`

Write 3 cannot be avoided without losing the sliding idle window. The write
count is a known cost, not an oversight. Measure it in Phase 5.

## Email uniqueness without case sensitivity

A comment in code does not enforce anything. Storing lowercase and
comparing without case sensitivity are different requirements.

```sql
-- Option 1: citext (case-insensitive comparison, value stored as given).
CREATE EXTENSION IF NOT EXISTS citext;
-- email citext NOT NULL UNIQUE

-- Option 2: text + CHECK (enforces that the value is stored in lowercase).
-- email text NOT NULL UNIQUE,
-- CONSTRAINT users_email_lowercase CHECK (email = lower(email))
```

A third option for case-insensitive uniqueness only is
`CREATE UNIQUE INDEX ON users (lower(email))`.

`citext` was chosen in the ERD: `Steven@x.com` and `steven@x.com` collide
on the `UNIQUE` constraint. `citext` does not automatically convert the stored
value to lowercase.

Option 2 is an alternative when the stored value must always be lowercase.
The `CHECK` constraint rejects values that do not satisfy the rule; it does
not transform them.

## Argon2id versus SHA-256

**Passwords** have low entropy because humans choose them and dictionaries
exist. A fast hash allows an attacker to try millions of candidates per second
against a leaked database. Argon2id is deliberately slow and memory-intensive
and includes a random salt.

**Refresh tokens** are 256-bit cryptographically random values. Brute-forcing
them is not viable regardless of hash speed. SHA-256 allows storing a hash
without retaining the secret; a slow hash would add no practical security here.

**Lookup**: SHA-256 is deterministic. The hash of the received token is computed
and looked up directly with `WHERE token_hash = $1`. Argon2id with a random salt
is not deterministic and does not allow that lookup; a different mechanism such
as a public identifier would be needed to locate the row before verifying the
secret. That is not the design chosen here.

## Refresh-token family lifecycle

- Each refresh token belongs to exactly one family. The family identifies
  the user who owns it.
- Family timestamps are required except `revoked_at`, which is nullable.
  On token records, only `used_at` is nullable.
- `absolute_expires_at` is established when the family is created and is
  never extended by rotation.
- `idle_expires_at` is initialized at creation and advanced only after a
  successful refresh. It must not exceed `absolute_expires_at`.
- Exact absolute and idle durations must be defined before implementation.
- A refresh requires a usable token and a family that is neither revoked
  nor expired by either deadline.
- Token consumption, replacement insertion, and the family's idle expiration
  update must be atomic. The concurrency strategy is chosen in Phase 3.
- The MVP has no grace period. Reuse of a known consumed token from an
  otherwise active family revokes the family, even if the family has not
  reached either deadline. Legitimate retries can therefore require
  re-authentication.
- Family revocation must be committed before returning a reuse error.
- Used-token history is retained while its family can still renew sessions.
  Individual token age alone does not make that history disposable.
- Cleanup may delete a family and its tokens after family revocation or
  either family deadline, subject to retention requirements. Cleanup must
  coordinate with concurrent rotation.
- These deadlines stop refreshes. Already-issued access tokens remain
  valid until their own expiration under local JWT validation.

## Expiration indexes — evaluate in Phase 5

Do not add expiration indexes by default. Measure cleanup queries,
write cost, and storage before deciding whether indexes on `idle_expires_at`,
`absolute_expires_at`, or family `revoked_at` are justified.