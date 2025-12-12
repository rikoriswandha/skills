# Views: Inertia (server-driven SPA)

## Positioning

Inertia is backend-agnostic. AdonisJS provides an adapter for it. Familiarity with Inertia concepts is assumed.

## Starter kit recommendation

When starting a new project with Inertia, prefer the Inertia starter kit.

## Server-side integration points

### Middleware

- When configuring the Inertia package, an `inertia_middleware` is registered in `start/kernel.ts`.
- This middleware sets up the `inertia` object on the HttpContext.

### Rendering pages

- Use `inertia.render(...)` to render an Inertia page.
- The page name passed to `inertia.render(...)` is resolved relative to the `inertia/pages` directory.
- For simple cases, use the routing shortcut `router.on().renderInertia()`.

### Root template (Edge)

Inertia still relies on a root Edge template for the initial page visit.

- Include CSS/JS assets.
- Include the `@inertia` tag.
- Load the client entrypoint using the `@vite` tag.

## Client-side integration points

### Client entrypoint

The client entrypoint is responsible for:

- Creating the Inertia app.
- Resolving the page component.

The component name passed from `inertia.render(...)` is provided to the resolver, which must return the component to render.

## Shared data and typing

### Shared props

Use shared props to avoid repeating the same data shaping in every controller.

### `InferPageProps`

- Shared props and per-page props can be typed via `InferPageProps`.
- `InferPageProps` performs type-level serialization of values:
  - Passing a `Date` will typically infer as `string`.

### Avoid passing raw Lucid models

Passing an AdonisJS model instance to `inertia.render(...)` can lead to weak inferred types (for example `ModelObject`). Prefer:

- Serializing models explicitly.
- Passing plain objects with a deliberate shape.

## Type sharing between backend and the Inertia app

The Inertia app is typically a separate TypeScript project (its own `tsconfig.json`). Some Adonis types are only available when modules are imported (module augmentation).

- Use reference directives when needed.
- Avoid importing backend runtime modules into the frontend bundle.

### Vite pitfall: `Top-level await is not available...`

This error often indicates backend code is being pulled into the frontend bundle.

- Prefer `import type` when sharing types.
- Avoid non-type imports from backend packages in the Inertia app.

## SSR guidance

- The Inertia starter kit includes SSR support out of the box.
- SSR requires a server entrypoint similar to the client entrypoint.
- Ensure the Vite config has the Inertia Vite plugin registered and that the server entrypoint path is correct.

### SSR allowlist

When using SSR, consider rendering only selected routes/pages on the server.

- SSR public/SEO-sensitive pages.
- Skip SSR for authenticated dashboards when it brings limited value.

## Testing Inertia responses

Use Inertia-aware assertions (for example assertions that validate returned props contain subsets) to validate server responses at the boundary.

## Asset versioning

Inertia supports asset versioning out of the box so re-deployments serve the latest client assets.
