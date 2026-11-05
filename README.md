# Gatekeeper

Gatekeeper is a centralized identity provider implementing OAuth 2.1 (Authorization Code + PKCE) and OpenID Connect, issuing short-lived JWT access tokens that client apps verify locally via a cached JWKS.

## Status

**Phase 1: architecture and design decisions (ADRs).** No implementation yet.

## Planned stack

- **Runtime:** Node.js 26 LTS + TypeScript (strict)
- **Framework:** Fastify
- **Database:** PostgreSQL (users, roles, clients, refresh tokens)
- **Cache / ephemeral state:** Redis (rate limiting, authorization codes, revocation)
- **ORM:** Drizzle or Prisma (decision pending, see `docs/adr/`)
- **Password hashing:** Argon2id
- **Testing:** Vitest
- **Local environment:** WSL2 (Ubuntu 24.04)

## Planned features

### MVP-1: Core authentication

- Email + password registration and login (Argon2id).
- Short-lived JWT access tokens (15 min).
- Refresh tokens with rotation and family-based reuse detection. Reusing a token revokes the whole family.
- Logout (revokes the refresh token family) and `GET /me`.
- RBAC: roles, permissions, and admin role assignment.
- Rate limiting on login and registration.

### MVP-2: OAuth 2.1 / OIDC provider

- OAuth client registration.
- Authorization Code flow with PKCE (`/authorize`, `/token`).
- ID token, `/userinfo`, discovery (`/.well-known/openid-configuration`), and JWKS.
- SSO through an IdP session cookie.

## Architecture decisions

Key decisions are recorded as ADRs in [`docs/adr/`](docs/adr/).
