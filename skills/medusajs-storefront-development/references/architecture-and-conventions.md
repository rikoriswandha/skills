# Architecture and conventions (Medusa v2 storefront)

## Positioning

A Medusa storefront is installed, built, and hosted separately from the Medusa application. Treat the storefront as a first-class application with its own runtime, routing, state management, caching, and deployment concerns.

Use Medusa’s Store API routes (directly) or the Medusa JS SDK (recommended) as the integration boundary.

## Key concepts

- SDK-first integration: centralize Store API calls behind a single SDK module.
- Publishable API key boundary: all `/store` requests require a publishable API key.
- Sales channel scope: the publishable API key controls which products are visible.
- Region context: pricing, currencies, and availability depend on region.
- Cart as a persisted session: cart ID is a durable identifier that must be stored client-side.

## Recommended module boundaries

- `lib/sdk`: SDK initialization and shared request configuration.
- `lib/commerce`:
  - `products` queries
  - `regions` queries
  - `cart` operations
  - `customer` operations
- `state` (or equivalent): cart state container (context/store) and persistence adapter.
- `ui`: presentational components only.

Keep the SDK module free of UI assumptions. Keep UI components free of transport details.

## Folder layout (framework-agnostic)

- `src/` (or equivalent)
  - `lib/sdk.*`: initialize `@medusajs/js-sdk` client.
  - `lib/medusa/*`: thin wrappers around SDK calls (optional).
  - `state/cart.*`: cart state + persistence.
  - `pages/` or `routes/`: routing layer.
  - `components/`: UI components.

Keep the integration layer stable even when the UI framework changes.

## Environment configuration

Define these environment variables:

- `NEXT_PUBLIC_MEDUSA_BACKEND_URL` (or framework-specific public env equivalent)
- `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` (or framework-specific public env equivalent)

Ensure these values are accessible in the storefront runtime where requests originate.

## Data ownership and state rules

- Server state (Store API responses)
  - Cache intentionally.
  - Revalidate on catalog updates.
  - Treat product and region data as mostly cacheable.
- Client state
  - Persist `cart_id`.
  - Persist region selection when the UX allows manual changes.
  - Avoid persisting the full cart payload; re-fetch after mutations.

## Caching conventions

### General guidance

- Cache catalog data (products, categories, collections) when possible.
- Avoid caching cart/customer data unless the framework provides safe per-user caching.
- After mutations, re-fetch cart to reflect totals, taxes, promotions, and shipping calculations.

### Next.js-specific guidance (optional)

If using Next.js App Router:

- Pass `next: { tags: [...] }` in the JS SDK request options to tag cached responses.
- Use `revalidateTag("tag")` to purge cached catalog data when needed.
- Keep cart-related requests uncached (`cache: "no-store"` or equivalent) unless explicitly safe.
