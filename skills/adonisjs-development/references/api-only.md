# API-only (AdonisJS v6)

This reference focuses on building API-only backends with AdonisJS v6.

## Goals

- JSON-first HTTP responses.
- Strict validation at the boundary.
- Clear authentication and authorization boundaries.
- Predictable error responses.
- Functional tests that exercise real HTTP flows.

## Architectural conventions

- Keep controllers thin:
  - Validate input.
  - Authenticate and authorize.
  - Orchestrate domain logic.
  - Return a response.
- Do not leak persistence or authorization rules into route definitions.
- Prefer consistent response envelopes and error formats.

## Routing

- Prefer controller actions for non-trivial endpoints.
- Use route groups for:
  - Prefixing routes (for example `/v1`).
  - Applying middleware consistently.
- Group middleware runs before middleware applied on individual routes.

## Request validation (VineJS)

- Validate input at the controller boundary using VineJS.
- Create one validator per action.
- Do not wrap validation calls in try/catch by default.
  - Validation exceptions are converted to HTTP responses automatically.

### Content negotiation

- The global exception handler uses content negotiation and returns a response based on the `Accept` header.
- For API clients, send `Accept: application/json`.

## Responses and status codes

- Use the response instance (`ctx.response`) to set status and send JSON.
- Use `response.status(...)` to override status codes.
- Use `response.safeStatus(...)` when status should only be set if it is currently undefined.

## Error handling and exceptions

### Where errors are converted to responses

- Exceptions raised during an HTTP request are handled centrally.
- Customize exception-to-response behavior in `app/exceptions/handler.ts` (the `HttpExceptionHandler`).

### Custom exceptions

- Self-handle custom errors by implementing a `handle` method on the exception class.
- Convert the error into a response using `ctx.response.send(...)`.

## Authentication for APIs (recommended defaults)

### Prefer access tokens for API clients

Use access tokens when the server cannot rely on cookies and sessions.

- Tokens are cryptographically secure random values.
- A hash of the token is stored in the database.
- Tokens can have abilities.
- After authentication, the user object has `currentAccessToken` to inspect abilities/expiration.

### Token handling guidance

- Treat tokens as secrets. Clients must store them securely.
- Prefer short-lived tokens with rotation when the threat model requires it.
- Use token abilities to reduce blast radius.

## Authorization

- Use Bouncer for authorization checks.
- Perform authorization checks before writes.

## Testing (API-only)

- Store functional tests in `tests/functional`.
- Use `@japa/runner`.
- For database-backed endpoints, keep DB clean between tests:
  - Prefer `testUtils.db().withGlobalTransaction()` when applicable.

## Nice-to-have ecosystem packages (optional)

Treat these as optional add-ons. Prefer official packages when they exist.

### JWT authentication (optional)

Use JWT only when a product requirement forces it (for example interoperability constraints). Otherwise, prefer opaque access tokens.

- Package: `adonisjs-jwt`
- https://packages.adonisjs.com/packages/adonisjs-jwt

Trade-offs to consider:

- Revocation and rotation strategy.
- Token leakage impact.
- Session invalidation requirements.

### OpenAPI generation (optional)

- Package: `@foadonis/openapi`
- https://packages.adonisjs.com/packages/foadonis-openapi

Use when API documentation/SDK generation is required.

### Security headers (optional)

- Package: `@adonisjs/shield`
- https://packages.adonisjs.com/packages/shield

Use when needing a maintained baseline for web security headers. For pure APIs, apply only what is relevant.

### API testing helpers (optional)

- Package: `@japa/api-client`
- https://packages.adonisjs.com/packages/api-client

Use to simplify API testing workflows.

## Cross-reference

- `references/http-and-validation.md`
- `references/auth-and-authorization.md`
- `references/testing-with-japa.md`
- `references/ecosystem-packages.md`
