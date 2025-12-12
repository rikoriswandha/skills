# Example: Feature recipe (Create cart and persist cart ID)

## Goal

Create a cart on first entry and persist the cart ID client-side for later retrieval.

## Recommended flow

1. Resolve `region_id` (default or selected by user).
2. Read `cart_id` from persistent client storage.
3. If `cart_id` exists:
   - Retrieve the cart.
   - If retrieval fails, clear stored ID and create a new cart.
4. If `cart_id` does not exist:
   - Create a new cart.
   - Store the cart ID.

## Create cart

```ts
sdk.store.cart
  .create({
    region_id: region.id,
  })
  .then(({ cart }) => {
    // Persist cart.id
    console.log(cart.id);
  });
```

## Persist cart ID

Example using `localStorage`:

```ts
localStorage.setItem('cart_id', cart.id);
```

## Retrieve cart

```ts
sdk.store.cart.retrieve(cartId);
```

## Sales channel considerations

If a publishable API key is scoped to multiple sales channels, specify `sales_channel_id` when creating the cart:

```ts
sdk.store.cart.create({
  region_id: region.id,
  sales_channel_id: 'sc_123',
});
```

## Guest to logged-in transition

If the cart was created for a guest and the customer logs in later, associate the cart with the customer when required by the chosen UX flow.
