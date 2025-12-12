# Example: Feature recipe (Plugin + Custom API Route)

## Goal

Implement a custom API endpoint shipped as a plugin that:

- Exposes a backend route under `src/api`.
- Uses `authenticate` middleware for access control.
- Delegates business logic to a workflow or module service.

## Recommended structure

- Plugin repository:
  - `src/api/custom/health/route.ts`
  - `src/api/middlewares.ts`
  - `src/workflows/...` (when needed)
  - `src/modules/...` (when needed)

## API route handler

- Export the handler for the required HTTP method.
- Resolve dependencies from `req.scope`.
- Avoid embedding business rules in the handler.

Reference shape:

```ts
import type { MedusaRequest, MedusaResponse } from '@medusajs/framework/http';

export const GET = async (req: MedusaRequest, res: MedusaResponse) => {
  res.json({ ok: true });
};
```

## Protect the route

- Register middleware matchers in `src/api/middlewares.ts`.
- Apply `authenticate("user" | "customer", ...)` based on the actor.

## Plugin registration

- Register the plugin in the consuming app’s `medusa-config.ts`.
- Provide options via the plugin’s `options` object.

## Tests

- Add HTTP integration tests for success and auth failures.
- Keep fixtures minimal and deterministic.
