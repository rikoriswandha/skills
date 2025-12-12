---
name: adonisjs-development
description: This skill should be used when the user asks to "build an AdonisJS v6 feature", "create a controller", "define routes", "add VineJS validation", "set up Lucid models/migrations/seeders", "configure authentication guards", "protect routes with auth middleware", "add Bouncer policies/abilities", "write Japa tests", "build Edge pages", or "set up Inertia" in an AdonisJS application.
---

# AdonisJS Development (v6)

## Scope

Provide opinionated, best-practice guidance for developing AdonisJS v6 applications across:

- API endpoints (JSON)
- Server-rendered pages with Edge
- Hybrid pages with Inertia

## Operating principles

- Prefer TypeScript-first patterns and strict types.
- Keep HTTP controllers thin: validate, authorize, orchestrate, return.
- Validate input at the controller boundary using VineJS validators.
- Create one validator per action (create/update/delete/etc.).
- Use Lucid for persistence and relationships; keep database operations in cohesive model/service units.
- Use authentication middleware to protect routes; use Bouncer for authorization checks.
- Favor route grouping and middleware stacking for cross-cutting concerns.
- Keep `adonisrc.ts` free of application-specific logic and environment conditionals.

## Initial triage for any request

1. Identify target interface.
   - API endpoint (JSON)
   - Edge page
   - Inertia page
2. Identify target boundary.
   - Route handler (inline closure)
   - Controller action
3. Identify data and security needs.
   - Request validation (VineJS)
   - Authentication (guards + `auth` middleware)
   - Authorization (Bouncer abilities/policies)
4. Identify persistence needs.
   - Existing Lucid models and relationships
   - New migration/seed/factory requirements
5. Identify testing scope.
   - Functional tests (HTTP) vs unit tests
   - Database isolation strategy

## Standard “feature recipe” (recommended order)

### 1) Define the contract

- Define request/response shape.
- Define validation rules and error behavior.
- Define authentication and authorization requirements.

### 2) Add/adjust routes

- Prefer controller actions for non-trivial logic.
- Use route groups to share middleware.
- Ensure middleware ordering is intentional: group middleware runs before per-route middleware.

### 3) Implement controller action

- Validate request data using a dedicated validator.
- Authenticate/authorize early.
- Delegate domain logic to services/models.
- Return a clear response:
  - API: JSON + correct status codes.
  - Edge: render templates and use flash/session validation errors.
  - Inertia: return Inertia responses and handle validation errors consistently.

### 4) Add a VineJS validator per action

- Create validators inside `app/validators`.
- Compile schemas (via `vine.compile`) and export them as constants.
- Avoid try/catch around validation: AdonisJS converts validation exceptions into HTTP responses.

### 5) Implement persistence with Lucid

- Prefer explicit relationships and correct serialization.
- When changing schema:
  - Add a migration under `database/migrations`.
  - Add/adjust seeders under `database/seeders` when initial data is required.
  - Add factories for tests and fixture-like generation.

### 6) Add authentication + authorization

- Protect routes using the `auth` middleware (registered as named middleware in `start/kernel.ts`).
- Implement authorization using Bouncer:
  - Abilities for simple checks
  - Policies for model-scoped checks
- Keep authorization checks near the controller boundary (before writes).

### 7) Write tests

- Store tests in `tests/` and organize by type:
  - `tests/functional` for HTTP flows
  - `tests/unit` for pure logic
- Use `@japa/runner` for tests and `test.group` for structure.
- For database tests, keep the DB clean between tests:
  - Prefer `testUtils.db().withGlobalTransaction()` for isolation.
  - Use migration hooks in `tests/bootstrap.ts` as needed.

## Checklists

### API endpoint checklist

- Route added and grouped logically.
- Request validated using a dedicated VineJS validator.
- Auth protected when required.
- Authorization enforced using Bouncer.
- Lucid reads/writes are safe and transactional when needed.
- Proper status codes and error formats.
- Functional tests cover success + failure + auth/authorization.

### Edge page checklist

- Route and controller action aligned with page responsibilities.
- Input validated at controller boundary.
- Validation errors surfaced through the standard Adonis error handling (HTML-friendly via session middleware).
- Authorization checks applied for sensitive pages.
- Functional tests cover GET rendering and POST flows.

### Inertia checklist

- Inertia integration is consistent with chosen starter kit.
- Controller returns Inertia responses.
- Validation and auth errors are surfaced consistently.
- Tests cover server-side behavior and redirects/responses.

## Additional resources (load on demand)

### Reference files

- `references/architecture-and-conventions.md`
- `references/http-and-validation.md`
- `references/auth-and-authorization.md`
- `references/database-and-lucid.md`
- `references/testing-with-japa.md`
- `references/api-only.md`
- `references/views-edge.md`
- `references/views-inertia.md`
- `references/ecosystem-packages.md`

### Examples

- `examples/feature-recipe-create-post.md`
- `examples/middleware-and-bouncer.md`
- `examples/env-and-config.md`
