# Example: Protect custom routes with `authenticate`

## Goal

Define API middlewares that protect different route groups with explicit actor types and auth methods.

## Middleware definition

- Use `defineMiddlewares`.
- Define matchers precisely.
- Apply `authenticate` with explicit actor + methods.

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

## Notes

- Prefer applying authentication at the middleware layer.
- Keep API routes free of auth duplication.
