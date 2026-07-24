# Testing Guide

Run through this after completing `SETUP-GUIDE.md`. It's organized so the highest-risk items
(security, money-affecting logic) come first.

## 1. Row Level Security — the most important tests

These verify the database itself refuses unauthorized access, independent of any frontend code
being correct.

**As an anonymous (logged-out) session:**
```js
const sb = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

// Should work — active products are public
await sb.from('product_catalog').select('*'); // ✅ returns 14 products

// Should return an error — cost_price column was revoked from anon/authenticated
await sb.from('products').select('cost_price'); // ✅ should error, not return data

// Should return empty, not an error and not real data
await sb.from('admin_overview').select('*'); // ✅ empty result
await sb.from('orders').select('*'); // ✅ empty (anon has no SELECT grant on orders at all)

// Should fail — no public INSERT policy on orders exists
await sb.from('orders').insert({ customer_full_name: 'Test', ... }); // ✅ should error
```

**As a logged-in customer (non-admin):**
```js
await sb.auth.signInWithPassword({ email: 'customer@example.com', password: '...' });

// Should only return this customer's own orders, never anyone else's
await sb.from('orders').select('*, order_items(*)'); // ✅ own orders only

// Should NOT include cost_price even on their own order items
await sb.from('order_items').select('cost_price'); // ✅ should error (column revoked)

// Should return empty — not an admin
await sb.from('admin_overview').select('*'); // ✅ empty
await sb.from('admin_customers').select('*'); // ✅ empty (or just their own row, see docs)

// Should fail — can't write to someone else's profile
await sb.from('profiles').update({ role: 'admin' }).eq('id', 'someone-elses-uuid'); // ✅ should error/no-op
```

**As an admin:**
```js
await sb.auth.signInWithPassword({ email: 'admin@example.com', password: '...' });

await sb.from('admin_overview').select('*').single(); // ✅ real numbers
await sb.from('orders').select('*'); // ✅ all orders, every customer
await sb.from('products').insert({ ... }); // ✅ succeeds
```

If any of the ✅ outcomes above don't match, stop and fix the RLS policy before testing anything
else — this is the layer that keeps customer data and your profit margins private.

## 2. Checkout flow (the core business logic)

1. **Happy path**: add 2–3 items to cart on the live site, go through checkout with a real name/
   phone/address, place the order.
   - [ ] Success screen appears
   - [ ] A row exists in `orders` with the correct `order_number`, `total`, `customer_full_name`
   - [ ] Matching rows exist in `order_items`
   - [ ] The corresponding `products.stock` values decreased by the ordered quantities
   - [ ] `products.total_sold` increased
   - [ ] An email arrived at `STORE_NOTIFICATION_EMAIL` with the correct order details

2. **Out-of-stock handling**: manually set a product's stock to `1` in Studio, then try to order
   `2` of it.
   - [ ] Checkout fails with a clear "no longer has enough stock" message
   - [ ] **No** row was created in `orders` (the whole transaction rolled back — verify no partial
     order exists)
   - [ ] The product's stock is unchanged (still `1`, not decremented then rolled back
     incorrectly)

3. **Concurrent checkout (race condition test)**: set a product's stock to `1`. Open two browser
   tabs, add that product to cart in both, and click "Place Order" in both as close together as
   possible.
   - [ ] Exactly one order succeeds; the other gets the out-of-stock error
   - [ ] Stock ends at `0`, not `-1` (this is what the `FOR UPDATE` row lock in `place_order()`
     guarantees — see the comment in `0001_init.sql`)

4. **Guest order tracking**:
   ```js
   fetch(`${SUPABASE_URL}/functions/v1/order-lookup?orderNumber=SS-XXXX&phone=03001234567`, {
     headers: { apikey: SUPABASE_ANON_KEY }
   })
   ```
   - [ ] Correct phone → returns order details (no `cost_price`/profit fields present)
   - [ ] Wrong phone → `404 Order not found` (not a different error that reveals the order exists)
   - [ ] Nonexistent order number → same `404`, indistinguishable from the wrong-phone case

## 3. Contact form & newsletter

- [ ] Submitting the contact form creates a row in `contact_messages` and emails
      `STORE_NOTIFICATION_EMAIL`
- [ ] Subscribing a new email creates a row in `subscribers` with `is_active = true`
- [ ] Subscribing the same email twice doesn't create a duplicate row (upsert works)
- [ ] Unsubscribing sets `is_active = false` without deleting the row

## 4. Reviews

- [ ] A logged-in customer can submit one review per product
- [ ] Submitting a second review for the same product fails (unique constraint)
- [ ] After a new review is inserted, the product's `ratings_average`/`ratings_count` update
      automatically (check the trigger fired)
- [ ] The new review appears in the `product_catalog` view's `reviews` array on the next page load

## 5. Frontend regression check

Since this migration changed *when* products load (async instead of instant), specifically
verify nothing visually broke:

- [ ] Showcase grid cards fade/slide in on scroll exactly as before (not appearing instantly with
      no animation, and not failing to appear at all)
- [ ] "Add to Bag" works on every product card, including ones added after the initial page load
      completed
- [ ] Product detail page (`product.html?id=...`) loads the correct product, images, 3D viewer,
      specs, and related products
- [ ] No console errors on either page load
- [ ] Page load feels reasonably fast — if the Supabase fetch feels slow, check you're not
      accidentally running an unindexed query (the migrations already add indexes on the columns
      that matter: `status`, `category`, `slug`, full-text search)

## 6. Storage

- [ ] Uploading a product image via `supabase.storage.from('product-assets').upload(...)` as an
      admin succeeds
- [ ] The same upload attempted while logged out, or as a non-admin, fails
- [ ] The resulting public URL loads the image in a browser with no auth required
