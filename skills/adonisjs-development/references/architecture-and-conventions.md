# Architecture and conventions (AdonisJS v6)

## Positioning

AdonisJS is a TypeScript-first Node.js framework with a strong preference for explicit structure. Treat the default conventions as the baseline and deviate only when a clear benefit exists.

## Key application concepts

- The application boots through entrypoints under the `bin` directory.
- AdonisJS uses Ignitor to wire up and start the application.
- The `start` directory is for boot-time wiring (preload files, kernel/middleware registration, etc.).

## Folder structure principles

- `start/`:
  - Keep boot-time wiring here.
  - Use preload files for configuring framework-adjacent concerns.
- `app/`:
  - Keep HTTP-layer artifacts (controllers, middleware, validators) and domain code.
  - Prefer feature grouping through coherent naming and folders when the app grows.
- `database/`:
  - Keep migrations, seeders, and factories.
- `tests/`:
  - Keep tests organized by type (unit, functional, etc.).

## Preload files

- Use preload files when configuration must happen during boot.
- Examples include configuring VineJS custom messages/reporters.

## `adonisrc.ts`

- Treat `adonisrc.ts` as workspace configuration used by tooling.
- Avoid application-specific code and environment-specific conditionals.
- Use it for:
  - Providers
  - Command aliases
  - Meta files to include in production builds

## Environment variables

Dotenv file load precedence is:

- `.env.[NODE_ENV].local`
- `.env.local` (not loaded in `test` and `testing` environments)
- `.env.[NODE_ENV]`
- `.env`

Add `.env` to `.gitignore` when storing secrets.

## Middleware topology

AdonisJS has multiple middleware stacks:

- Server middleware stack: Intercepts requests before routing. Use for cross-cutting server concerns.
- Router/global middleware and named middleware stacks: Run once a route is matched.

Group middleware runs before middleware applied on individual routes inside the group.

## Deployment conventions

- Run the production server via `node server.js`.
- Prefer a process manager (for example pm2) for production process supervision.

## Recommended reading pointers

- Folder structure and `start` directory rationale.
- Application boot lifecycle and preload timing.
- Middleware execution flow.
