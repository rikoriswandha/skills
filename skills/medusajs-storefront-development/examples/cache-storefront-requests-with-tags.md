# Example: Cache storefront requests with tags (Next.js App Router)

## Goal

Cache catalog requests and invalidate them by tag when needed.

This is optional and framework-specific. For frameworks without a built-in tagging cache, implement caching using the framework’s recommended server-state caching strategy.

## Tag a cached request

Pass `next.tags` in the JS SDK options (the last parameter):

```ts
sdk.store.product.list(
  {},
  {
    next: {
      tags: ['products'],
    },
  }
);
```

## Invalidate cached data

Use tag-based invalidation:

```ts
import { revalidateTag } from 'next/cache';

revalidateTag('products');
```

## Guidance

- Tag product lists, product details, and collection/category data.
- Avoid caching cart and customer session requests unless the framework provides safe per-user caching.
- After cart mutations, re-fetch the cart and render server-calculated totals.
