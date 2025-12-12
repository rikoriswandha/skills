# Publishable API keys and sales channels

## What a publishable API key is

Publishable API keys:

- Are created by admin users.
- Are intended for client-side usage (storefronts).
- Define the scope of requests to Store API routes.

All requests to `/store` routes must include a publishable API key.

## Why sales channels matter

Publishable API keys are associated with one or more sales channels.

When a publishable API key is passed with a request, the Medusa backend infers the sales channel and scopes returned resources accordingly.

Common symptom of missing scope:

- Product listings return empty or incomplete results.

## Create a publishable API key (Admin API)

Example:

```bash
curl -X POST 'http://localhost:9000/admin/api-keys' \
  -H 'Authorization: Bearer {token}' \
  -H 'Content-Type: application/json' \
  --data-raw '{
    "title": "Storefront Key",
    "type": "publishable"
  }'
```

## Attach sales channels to the key

Example:

```bash
curl -X POST 'http://localhost:9000/admin/api-keys/apk_123/sales-channels' \
  -H 'Authorization: Bearer {token}' \
  -H 'Content-Type: application/json' \
  --data-raw '{
    "add": ["sc_123"]
  }'
```

## Use the key from a storefront

### Direct Store API calls

Pass this header in every request:

- Header name: `x-publishable-api-key`

Example:

```bash
curl '{backend_url}/store/products' \
  -H 'x-publishable-api-key: {your_publishable_api_key}'
```

### JS SDK usage

When `publishableKey` is configured in the SDK initializer, the JS SDK handles adding the correct header.

## Operational guidance

- Treat publishable keys as public client credentials.
- Rotate keys when needed.
- Update storefront environment variables after key rotation.
- Ensure at least one region exists in the Medusa backend and is used for cart creation and pricing.
