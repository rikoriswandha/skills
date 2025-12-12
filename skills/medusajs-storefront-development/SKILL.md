---
name: medusajs-storefront-development
description: This skill should be used when the user asks to "build a Medusa storefront", "connect a storefront to Medusa", "set up @medusajs/js-sdk", "use publishable API keys", "implement product listing / PDP", "create and persist a cart", "implement checkout", "handle regions and sales channels", or "cache Store API requests" for a Medusa v2 application.
---

# MedusaJS Storefront Development (v2)

## Scope

Provide opinionated, best-practice guidance for building customer-facing storefronts that integrate with a **Medusa v2** backend.

Primary focus:

- Storefront-to-backend integration via **Store API** and **Medusa JS SDK** (`@medusajs/js-sdk`).
- Commerce flows:
  - Product discovery (catalog, categories, PDP)
  - Cart lifecycle
  - Customer authentication / account pages
  - Checkout (shipping, payment, completion)
- Storefront fundamentals:
  - Environment configuration
  - State management boundaries
  - Caching and data freshness

Non-goals:

- Building Medusa backend extension points (API routes, modules, workflows, plugins).
- Admin dashboard customization.

## Operating principles

- Treat the storefront as a separate application with its own architecture, deployment, and runtime concerns.
- Keep a single, centralized SDK entrypoint (one module responsible for initializing and exporting the JS SDK client).
- Treat the **publishable API key** as the client-side access boundary.
- Model commerce primitives explicitly:
  - Region
  - Sales channel
  - Cart ID
  - Customer session
- Create the cart early, persist its identifier client-side, and keep cart state globally accessible.
- Prefer explicit data ownership:
  - Server state (Store API responses): cache and revalidate intentionally.
  - Client state (UI): isolate to view components.
- Keep checkout operations resilient:
  - Handle retries and transient failures.
  - Avoid double-submission.
  - Re-fetch cart state after mutations.

## Initial triage for any request

1. Identify the storefront surface.
   - Product listing
   - Product details
   - Cart
   - Checkout
   - Account/auth
2. Identify the required Medusa primitives.
   - Publishable API key + sales channels
   - Region selection (currency/locale)
   - Cart creation / retrieval
   - Customer session (guest vs logged-in)
3. Identify data boundary and state ownership.
   - Server-state cache policy (fresh vs cached)
   - Client-state persistence (cart ID, selected region)
4. Identify integration mode.
   - JS SDK
   - Direct Store REST API
5. Identify failure modes.
   - Missing publishable key
   - No sales channel scope → empty product listings
   - Wrong region → pricing mismatch
   - Stale cart state

## Standard “feature recipe” (recommended order)

### 1) Establish connectivity and configuration

- Define environment variables for:
  - Backend base URL
  - Publishable API key
- Initialize the JS SDK in a single module and import it everywhere else.

### 2) Resolve storefront context (region + sales channel)

- Determine how the storefront decides region:
  - Geo-based selection
  - Manual selector persisted in storage
  - Default region
- Keep region ID accessible to pricing/cart operations.

### 3) Create or retrieve the cart

- Create a cart on first meaningful customer entry.
- Persist the cart ID client-side.
- On load, attempt to retrieve cart by ID; recreate if invalid/expired.

### 4) Implement catalog pages

- List products using Store API (via SDK).
- Implement pagination, filtering, and sorting using API parameters.
- Render prices based on region.

### 5) Implement cart mutations

- Add line items using variant IDs.
- Update quantities; remove items.
- Re-fetch cart after every write.

### 6) Implement customer flows (optional)

- Keep a clear distinction between:
  - Guest cart
  - Logged-in customer cart
- When customer logs in after cart creation, associate cart to customer if needed.

### 7) Implement checkout

- Ensure cart has:
  - Region
  - Shipping address
  - Shipping method
  - Payment session
- Complete cart and handle success/failure with clear UX.

### 8) Add caching and revalidation strategy

- Decide which endpoints can be cached:
  - Product listings and PDP data are good candidates.
  - Cart and customer data typically require fresh reads.
- If using a framework with advanced caching (for example Next.js App Router), use tagging-based invalidation where supported.

## Checklists

### Connectivity checklist

- Publishable API key exists and is scoped to at least one sales channel.
- Storefront sends the publishable API key with every Store API request (directly or via SDK).
- Backend URL is correct and reachable from the storefront runtime.

### Catalog checklist

- Product listing uses the correct sales channel scope.
- Region is determined before rendering prices.
- Pagination and filters are implemented using API parameters, not client-only filtering.

### Cart checklist

- Cart is created early and cart ID is persisted.
- Cart is re-fetched after every mutation.
- Cart can recover from invalid/expired ID by creating a new cart.

### Checkout checklist

- Guest vs logged-in behavior is defined.
- Shipping/payment flows re-fetch cart to reflect server-side calculations.
- Completion handles idempotency and avoids double-submission.

### Caching checklist

- Cache policy is explicit per query:
  - cached (time-based)
  - cached (tag-based)
  - no-cache / always fresh
- Cache invalidation strategy exists for catalog changes and promotions.

## Additional resources (load on demand)

### Reference files

- `references/architecture-and-conventions.md`
- `references/js-sdk-setup.md`
- `references/publishable-api-keys-and-sales-channels.md`
- `references/cart-and-checkout-flow.md`

### Examples

- `examples/connect-sdk-and-list-products.md`
- `examples/feature-recipe-create-cart-and-persist-id.md`
- `examples/cache-storefront-requests-with-tags.md`

### Official documentation

- https://docs.medusajs.com/resources/storefront-development
- https://docs.medusajs.com/resources/js-sdk
- https://docs.medusajs.com/api/store
