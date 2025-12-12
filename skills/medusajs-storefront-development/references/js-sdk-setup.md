# JS SDK setup (storefront)

## Install

Install the SDK and types in the storefront project:

```bash
npm install @medusajs/js-sdk@latest @medusajs/types@latest
```

## Initialize a single SDK instance

Create a single module that initializes and exports the SDK.

Example:

```ts
import Medusa from '@medusajs/js-sdk';

let MEDUSA_BACKEND_URL = 'http://localhost:9000';

if (process.env.NEXT_PUBLIC_MEDUSA_BACKEND_URL) {
  MEDUSA_BACKEND_URL = process.env.NEXT_PUBLIC_MEDUSA_BACKEND_URL;
}

export const sdk = new Medusa({
  baseUrl: MEDUSA_BACKEND_URL,
  debug: process.env.NODE_ENV === 'development',
  publishableKey: process.env.NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY,
});
```

Where:

- `NEXT_PUBLIC_MEDUSA_BACKEND_URL` is the storefront-visible URL of the Medusa application.
- `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` is the publishable API key token.

## Use the SDK for Store API requests

Example:

```ts
import { sdk } from '@/lib/sdk';

sdk.store.product.list().then(({ products }) => {
  console.log(products);
});
```

## Pass custom headers

Two approaches exist:

### 1) Global headers

Use when the same headers must be sent with every request.

```ts
const sdk = new Medusa({
  // ...
  globalHeaders: {
    'x-tracking-id': '123456789',
  },
});
```

### 2) Per-request headers

Use when only certain requests require custom headers.

```ts
sdk.store.product.list(
  { limit: 20, offset: 0 },
  { 'x-no-compression': 'false' }
);
```

## Caching tags (Next.js App Router)

If using Next.js App Router caching, pass `next.tags` in the per-request options:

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

Then purge cache using:

```ts
import { revalidateTag } from 'next/cache';

revalidateTag('products');
```

## Fallback: direct Store API calls

If not using the JS SDK, include the publishable API key header in every request to `/store` routes:

- Header name: `x-publishable-api-key`
