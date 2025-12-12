# Cart and checkout flow

## Cart lifecycle

Model a cart as a durable session identifier.

Recommended lifecycle:

- Create a cart the first time a customer accesses a page in the storefront.
- Persist the cart ID in client storage.
- On subsequent loads:
  - Read the cart ID
  - Retrieve the cart
  - Recreate the cart if the ID is missing/invalid

## Create a cart

A cart must be created with a `region_id`.

Example (JS SDK):

```ts
sdk.store.cart.create({
  region_id: region.id,
});
```

## Sales channel and cart creation

Cart association depends on sales channels:

- Store API requests are scoped to sales channels via the publishable API key.
- Only products matching the cart’s sales channel(s) can be added.

To force a specific sales channel (when multiple sales channels exist), pass `sales_channel_id` during cart creation:

```ts
sdk.store.cart.create({
  region_id: region.id,
  sales_channel_id: 'sc_123',
});
```

## Guest vs logged-in customers

Rules:

- If a cart is created for a logged-in customer, the cart is automatically associated.
- If a cart is created for a guest and the customer logs in later, explicitly associate the cart to the customer (when required by the chosen flow).

## Cart state propagation

Keep cart details accessible across the app:

- Create a cart state container (context/store).
- Store only the cart ID persistently.
- Re-fetch cart after mutations.

Avoid duplicating cart calculations client-side.

## Checkout sequencing

Implement checkout as a state machine over cart mutations:

- Ensure region is set.
- Set shipping address.
- Select shipping method.
- Initialize and select payment session.
- Complete the cart.

After each step:

- Re-fetch the cart.
- Render server-calculated totals.

## Resilience patterns

- Prevent double submissions of completion.
- Re-fetch on transient errors.
- Keep mutation functions idempotent where possible.
