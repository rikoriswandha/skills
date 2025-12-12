# Authentication and authorization (Auth + Bouncer)

## Authentication

### Guards

Choose an authentication guard that matches the client:

- Basic auth: HTTP Authentication framework using `Authorization` header.
- Access tokens: Token-based authentication for APIs.

### Protecting routes

- Protect routes using the `auth` middleware.
- The `auth` middleware is registered as named middleware in `start/kernel.ts`.

### Request state

- Use `auth.isAuthenticated` to check authentication state.
- When authenticated, `auth.user` will be defined.

### Exceptions

- The auth middleware throws `E_UNAUTHORIZED_ACCESS` when not authenticated.
- AdonisJS converts this exception into an HTTP response.

## Authorization with Bouncer

Use `@adonisjs/bouncer` for authorization checks:

- Abilities: Simple checks.
- Policies: Model- or resource-scoped checks.

### Performing authorization

- Use `bouncer.with(...)` to choose a policy.
- Use `bouncer.allows(...)` / `bouncer.denies(...)` for checks.

### Guidance

- Perform authorization checks at the boundary (controller) before executing writes.
- Centralize rules in abilities/policies to avoid duplicated logic.

### Templates

- For Edge templates, use `@can` and `@cannot` after pre-registering abilities and policies.
