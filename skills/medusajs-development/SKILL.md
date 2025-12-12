---
name: medusajs-development
description: This skill should be used when the user asks to "build a Medusa v2 backend feature", "create a Medusa API route", "add route middlewares", "protect routes with authenticate", "create a workflow/step", "extend Medusa with a custom module", "develop a Medusa plugin", "register a plugin in medusa-config.ts", or "use the Medusa CLI for plugin development".
---

# MedusaJS Development (v2)

## Scope

Provide opinionated, best-practice guidance for developing **Medusa v2.x backend** projects, with a focus on:

- API routes under `src/api/**/route.ts`
- Route middlewares via `defineMiddlewares` and authentication via `authenticate`
- Custom modules and services (Modules SDK)
- Workflows and steps (Workflows SDK)
- Plugin development and the plugin dev loop (first-class)
- Testing and deployment fundamentals

Non-goals:

- Storefront development (for example Next.js storefront)
- Admin UI customization

## Operating principles

- Prefer Medusa v2 extension points over ad-hoc patterns:
  - API routes
  - Middlewares
  - Modules/services
  - Workflows/steps
  - Plugins
- Keep API route handlers thin:
  - Validate and normalize input.
  - Resolve services from the container (`req.scope`).
  - Execute workflows for business operations.
  - Return a response.
- Prefer workflows for multi-step operations that need:
  - Explicit orchestration
  - Long-running execution
  - Compensation and recoverability
- Centralize cross-cutting concerns in middlewares:
  - Authentication/authorization boundary
  - Logging/metrics
  - Request parsing (when needed)
- Make plugins the primary packaging unit for reusable customizations:
  - Keep plugin configuration explicit in `medusa-config.ts`.
  - Pass options through the plugin’s `options` object.
  - Keep plugin boundaries clear and avoid leaking app-specific assumptions.

## Initial triage for any request

1. Identify the target extension point.
   - API route
   - Middleware
   - Workflow
   - Module/service
   - Plugin wiring
2. Identify the actor and access boundary.
   - Admin: `authenticate("user", ...)`
   - Store: `authenticate("customer", ...)`
   - Allowed methods: `session`, `bearer`, `api-key`
3. Identify where business logic should live.
   - Route: orchestration only
   - Workflow: business operation
   - Module/service: cohesive domain API
4. Identify how the change is delivered.
   - App-local customization
   - Plugin (preferred when reusable)
5. Identify testing scope.
   - HTTP integration tests
   - Module integration tests
   - Unit tests

## Standard “feature recipe” (recommended order)

### 1) Define the contract

- Define route path and HTTP method(s).
- Define request/response shape.
- Define actor and authentication methods.
- Define error behavior and status codes.

### 2) Decide packaging: app vs plugin

- Prefer a plugin when the feature is reusable.
- Prefer app-local code when the feature is tightly coupled to a single project.

### 3) Add or update middlewares

- Register middleware matchers intentionally.
- Apply `authenticate(...)` for protected routes.

### 4) Implement API route handler

- Resolve dependencies from `req.scope`.
- Delegate business logic to workflows/modules.
- Return `res.json(...)` or `res.send(...)`.

### 5) Implement module/service API

- Expose a cohesive service API for domain operations.
- Keep persistence and integration details inside the module.

### 6) Implement workflow/steps

- Use steps as the unit of side effects.
- Add compensation when steps are non-idempotent or need rollback behavior.
- Use `runAsStep` to compose existing workflows.

### 7) Test the feature

- Prefer integration tests for API routes and module behavior.
- Add unit tests for pure logic.

## Checklists

### API route checklist

- Route file path maps correctly under `src/api`.
- Handler uses `req.scope` for dependency resolution.
- Auth boundary enforced with `authenticate(...)` middleware when needed.
- Response shape and status codes are consistent.

### Plugin checklist

- Plugin is registered in `medusa-config.ts`.
- Plugin options are documented and validated at runtime.
- Local dev loop uses `plugin:develop` (when applicable).
- Plugin changes are testable in isolation.

### Workflow checklist

- Workflow has a stable name and clear inputs/outputs.
- Steps return `StepResponse` and use compensation when needed.
- Workflow orchestration is deterministic and composable.

## Additional resources (load on demand)

### Reference files

- `references/architecture-and-conventions.md`
- `references/project-setup-and-cli.md`
- `references/plugins.md`
- `references/api-routes-and-middlewares.md`
- `references/modules-and-services.md`
- `references/workflows-and-steps.md`
- `references/testing.md`
- `references/deployment.md`

### Examples

- `examples/feature-recipe-plugin-custom-api-route.md`
- `examples/feature-recipe-plugin-custom-module.md`
- `examples/feature-recipe-plugin-custom-workflow.md`
- `examples/middleware-authenticate-protected-routes.md`
