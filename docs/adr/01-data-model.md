# 01 - Data model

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

  refresh_tokens {
    uuid id PK
    uuid user_id FK "owner of the token"
    uuid family_id "groups all tokens from one login chain"
    text token_hash UK "SHA-256 of the token, never the raw token"
    timestamptz used_at "NULL = not used yet"
    timestamptz revoked_at "NULL = not revoked"
    timestamptz expires_at
    timestamptz created_at
  }

  users ||--o{ user_roles : "has role assignments"
  roles ||--o{ user_roles : "appears in user assignments"
  roles ||--o{ role_permissions : "has permission assignments"
  permissions ||--o{ role_permissions : "appears in role assignments"
  users ||--o{ refresh_tokens : "owns"
  users |o..o{ user_roles : "assigned"
```

## ON DELETE por FK

| FK | Regla | Razon |
|---|---|---|
| `user_roles.user_id -> users` | CASCADE | Si el usuario se borra, sus asignaciones no tienen sentido. |
| `user_roles.role_id -> roles` | RESTRICT | No se puede borrar un rol con usuarios asignados; la BD frena y obliga a reasignar primero. |
| `user_roles.assigned_by -> users` | SET NULL | Si el admin se borra, se conserva la asignacion y se pierde solo el "quien". |
| `role_permissions.role_id -> roles` | CASCADE | Un rol que deja de existir no necesita sus permisos. |
| `role_permissions.permission_id -> permissions` | RESTRICT | Borrar un permiso en uso cambiaria accesos sin avisar. |
| `refresh_tokens.user_id -> users` | CASCADE | Sin usuario, sus tokens deben desaparecer. |

## Indices

PostgreSQL indexa PK y UNIQUE automaticamente, pero **no las FK**.

```sql
-- refresh_tokens
CREATE INDEX idx_refresh_tokens_user_id    ON refresh_tokens (user_id);    -- cerrar todas las sesiones del usuario
CREATE INDEX idx_refresh_tokens_family_id  ON refresh_tokens (family_id);  -- revocar toda la familia
CREATE INDEX idx_refresh_tokens_expires_at ON refresh_tokens (expires_at); -- limpieza de tokens vencidos

-- tablas intermedias: la PK compuesta solo sirve para la columna de la izquierda
CREATE INDEX idx_user_roles_role_id             ON user_roles (role_id);
CREATE INDEX idx_role_permissions_permission_id ON role_permissions (permission_id);
```

- `token_hash` ya tiene indice por ser `UNIQUE`.
- La PK `(user_id, role_id)` sirve para buscar por `user_id`, pero **no** por `role_id` (un indice compuesto solo se aprovecha desde su primera columna). Por eso se anade el indice sobre `role_id`. Ademas acelera el chequeo del `RESTRICT` al borrar un rol.
- Lo mismo aplica a `role_permissions` con `permission_id`.

## Email en minusculas

Un comentario no obliga a nada. Dos formas de garantizarlo en la BD:

```sql
-- Opcion 1: citext (comparacion case-insensitive)
CREATE EXTENSION IF NOT EXISTS citext;
-- email citext NOT NULL UNIQUE

-- Opcion 2: text + CHECK (garantiza literalmente "stored lowercase")
-- email text NOT NULL UNIQUE,
-- CONSTRAINT users_email_lowercase CHECK (email = lower(email))
```

Una tercera variante es `CREATE UNIQUE INDEX ON users (lower(email))`.

Se eligio `citext` en el ERD: `Steven@x.com` y `steven@x.com` colisionan en el `UNIQUE`. Si se prefiere que el dato siempre quede en minusculas, usar la opcion 2.

## Argon2id vs SHA-256

- **Contrasenas**: tienen poca entropia (las elige un humano, hay diccionarios). Si se filtra la BD, un atacante puede probar millones de candidatos por segundo con un hash rapido. Por eso se usa Argon2id: es **deliberadamente lento y costoso en memoria**, y lleva **salt aleatorio**.
- **Refresh tokens**: son aleatorios de 256 bits, imposibles de adivinar por fuerza bruta aunque el hash sea rapido. Un hash lento no aportaria seguridad real.
- **Busqueda**: Argon2id con salt aleatorio da un hash distinto cada vez, asi que no se puede hacer `WHERE token_hash = $1`; habria que recorrer todos los tokens y verificar uno por uno. SHA-256 es determinista: se calcula el hash del token recibido y se busca directo por el indice unico.

### Índice sobre refresh_tokens.expires_at: a medir en Fase 5

Se evaluará si conviene crear un índice sobre `expires_at` para la
limpieza periódica de tokens vencidos.

Puede acelerar la búsqueda de tokens expirados, pero añade almacenamiento
y coste de mantenimiento a una tabla con escrituras frecuentes.

La decisión se tomará en Fase 5 con datos representativos, comparando el
rendimiento con y sin índice: duración de la limpieza, coste de las
escrituras, tamaño de la tabla y proporción de tokens vencidos.

Por ahora, no se incluye como índice obligatorio.