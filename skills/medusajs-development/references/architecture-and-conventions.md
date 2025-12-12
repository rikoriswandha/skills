# Architecture and conventions (Medusa v2)

## Positioning

Medusa v2 is a backend commerce framework built around explicit extension points: API routes, middlewares, modules/services, workflows/steps, and plugins. Treat these extension points as the baseline and avoid introducing parallel architectures.

## Key concepts

- Container-first dependency resolution: resolve services through the Medusa container.
- Request scope: access request-scoped container through `req.scope`.
- File-path routing: API route path is derived from file location relative to `src/api`.
- Middleware registration: register route and global middlewares using `defineMiddlewares`.

## Folder layout (typical)

- `src/api/`:
  - Define API endpoints using `route.ts` files.
  - Keep handlers thin and delegate to workflows/services.
- `src/modules/`:
  - Keep custom module code (module definition + service implementation).
  - Isolate domain logic and integrations.
- `src/workflows/`:
  - Keep custom workflows that orchestrate steps.
- `medusa-config.ts`:
  - Configure modules, providers, and plugins.

## Boundary guidance

- Route handler:
  - Parse input.
  - Authenticate.
  - Orchestrate.
  - Return response.
- Workflow:
  - Own business operations.
  - Compose steps and core workflows.
- Module/service:
  - Own cohesive domain APIs.
  - Encapsulate persistence and integration details.

## Naming and organization

- Prefer stable names for workflows and steps.
- Keep step names descriptive and consistent.
- Keep module identifiers stable and exported as constants.

## Configuration conventions

- Prefer explicit configuration in `medusa-config.ts`.
- Keep secrets in environment variables.
- Treat plugin options as public API.
