# API routes and middlewares (Medusa v2)

## API routes: conventions

- Create routes under `src/api/**/route.ts`.
- The route path is derived from the file path relative to `src/api`.
- Export handler functions named by HTTP method.

Example: GET route:

```ts
import type { MedusaRequest, MedusaResponse } from '@medusajs/framework/http';

export const GET = (req: MedusaRequest, res: MedusaResponse) => {
  res.json({
    message: '[GET] Hello world!',
  });
};
```

## Using the container (`req.scope`)

- Resolve services from `req.scope`.
- Keep route handlers orchestration-focused.

## Middlewares

- Register middlewares using `defineMiddlewares`.
- Prefer route matchers that are specific and intentional.
- Specify `method` when middleware should apply only to specific HTTP methods.

Example:

```ts
export default defineMiddlewares({
  routes: [
    {
      matcher: '/custom',
      middlewares: [
        (req, res, next) => {
          next();
        },
      ],
    },
    {
      matcher: '/custom',
      method: ['GET'],
      middlewares: [
        (req, res, next) => {
          next();
        },
      ],
    },
  ],
});
```

## Protect routes with `authenticate`

Apply authentication boundaries in middlewares.

```ts
import { defineMiddlewares, authenticate } from '@medusajs/framework/http';

export default defineMiddlewares({
  routes: [
    {
      matcher: '/custom/admin*',
      middlewares: [authenticate('user', ['session', 'bearer', 'api-key'])],
    },
    {
      matcher: '/custom/customer*',
      middlewares: [authenticate('customer', ['session', 'bearer'])],
    },
  ],
});
```

## Middleware matching notes

- Register global middlewares before route-specific middlewares.
- Prefer explicit matcher patterns over broad wildcards when possible.
