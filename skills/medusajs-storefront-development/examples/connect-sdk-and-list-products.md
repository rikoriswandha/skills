# Example: Connect SDK and list products

## Goal

Connect a storefront to a Medusa v2 backend and render a basic product listing using the Store API.

## Prerequisites

- Medusa backend running and reachable.
- Publishable API key created and scoped to at least one sales channel.
- At least one region exists.

## Initialize the SDK

Create an SDK module and export a single `sdk` instance.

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

## List products

```ts
import { sdk } from '@/lib/sdk';

sdk.store.product
  .list({
    limit: 20,
    offset: 0,
  })
  .then(({ products }) => {
    console.log(products);
  });
```

## Notes

- Ensure the publishable API key is scoped to a sales channel with products.
- Ensure region selection is implemented before rendering prices.
- Prefer server-side fetching for catalog pages when supported by the chosen framework.
