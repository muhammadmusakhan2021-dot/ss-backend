# Frontend Integration Guide

This documents **every single change** made to the existing frontend, why each one was
necessary, and example queries for anything an admin needs that has no dedicated Edge Function.

## What did NOT change

- No layout, CSS, animation, or component markup changed.
- No visual behavior changed — same hero, same showcase grid, same cart drawer, same checkout
  modal, same success screen.
- The cart itself is still 100% client-side (it always was — the old backend's cart API was
  never actually called by the frontend, so this migration doesn't touch that).

## Exact changes made, file by file

### `index.html`

1. **Script tag swap** (top of file): `products-data.js` → `supabase-client.js` +
   `checkout-api.js` + the Supabase JS SDK from CDN.
2. **Showcase grid render** (the `<script>` right after `#showcaseGrid`): the template markup is
   byte-for-byte identical; the only change is `renderShowcase()` now `await`s
   `window.loadProducts()` first (a network call) instead of assuming `PRODUCTS` already exists.
   It also now calls `initShowcaseCardAnimations()` and dispatches to
   `window.__afterProductsLoaded` after rendering, since those used to run automatically later in
   the page's script assuming the cards already existed synchronously.
3. **`.pcard` scroll animation registration**: converted from a one-time
   `gsap.utils.toArray('.pcard').forEach(...)` that ran at a fixed point in the script (assuming
   cards existed) into a named function `initShowcaseCardAnimations()`, called from step 2 once
   the cards actually exist. Same animation, same easing, same stagger — just triggered at the
   correct moment.
4. **"Add to Bag" button binding**: converted from directly binding a click listener to every
   `.add-to-bag` button at script-load time (which would silently do nothing for cards that don't
   exist yet) to event delegation on `#showcaseGrid`. Functionally identical click behavior,
   resilient to when the cards actually render.
5. **Checkout submit handler**: was a fake local-only success screen with no network call. Now
   calls `submitOrder(...)` (from `checkout-api.js`), shows a loading state on the button while
   the request is in flight, and shows the exact same success screen only after the order is
   actually saved — or the exact same shake/error treatment on failure. Also now reads the
   `ckPhone` field, which existed in the form but was never actually read before.

### `product.html`

1. Same script tag swap as `index.html`.
2. **Entire existing inline script wrapped in `(async function(){ ... })()`**, with a single
   `await loadProducts();` added at the very top. Every other line inside — the 3D viewer, image
   gallery, reviews, related products, cart, checkout — is completely unchanged and runs in the
   exact same order as before, just once the fetch resolves instead of instantly. This was the
   simplest correct fix because (unlike `index.html`, which only had 2–3 isolated blocks
   depending on product data) this entire page's script assumes a single `product` object is
   available from the very first line onward.
3. Same checkout submit handler fix as `index.html`.

### New files

- **`supabase-client.js`** — initializes the Supabase client and `loadProducts()`, which fetches
  the `product_catalog` view and reshapes each row into the exact object shape
  `products-data.js` used to hand-write (same field names: `c1`, `c2`, `eyebrow`, `shortDesc`,
  `specs` as `[label, value]` pairs, etc.) so no template code needed to change.
- **`checkout-api.js`** — `submitOrder(customerInfo, cart)`, a thin wrapper that maps the existing
  cart array to `{ productId, quantity }` pairs (looking up each product's real database UUID via
  `window.PRODUCTS[line.id].dbId`) and calls the `checkout` Edge Function.

---

## Example queries for things that don't have a dedicated Edge Function

These all run directly via `supabase-js` from a logged-in admin session (or Supabase Studio's SQL
Editor) — no custom backend route needed, since RLS already restricts them to admins.

```js
const sb = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
// after sb.auth.signInWithPassword({ email, password }) as an admin account:

// Dashboard overview cards
const { data: overview } = await sb.from('admin_overview').select('*').single();

// Sales over time (daily / weekly / monthly)
const { data: sales } = await sb.rpc('admin_sales_over_time', { p_period: 'daily' });

// Best/worst sellers
const { data: performance } = await sb.from('admin_product_performance').select('*');
const bestSelling = performance.slice(0, 10);
const worstSelling = [...performance].sort((a, b) => a.total_sold - b.total_sold).slice(0, 10);

// Visitor analytics
const { data: visitorSummary } = await sb.from('admin_visitor_summary').select('*').single();
const { data: devices } = await sb.from('admin_device_breakdown').select('*');
const { data: countries } = await sb.from('admin_country_breakdown').select('*');
const { data: topProducts } = await sb.from('admin_most_viewed_products').select('*');

// Customers
const { data: customers } = await sb.from('admin_customers').select('*');

// Inventory + stock alerts
const { data: inventory } = await sb.from('admin_inventory').select('*');
const lowStock = inventory.filter(p => p.stock_alert === 'low_stock');
const outOfStock = inventory.filter(p => p.stock_alert === 'out_of_stock');

// All orders (admin)
const { data: orders } = await sb.from('orders').select('*, order_items(*)').order('created_at', { ascending: false });

// Update order status (admin)
await sb.from('orders').update({ order_status: 'shipped', tracking_number: 'TRK123' }).eq('id', orderId);

// Contact messages
const { data: messages } = await sb.from('contact_messages').select('*').order('created_at', { ascending: false });
await sb.from('contact_messages').update({ is_read: true }).eq('id', messageId);

// Newsletter subscribers (+ CSV export client-side, replacing the old json2csv route)
const { data: subscribers } = await sb.from('subscribers').select('email, created_at').eq('is_active', true);
const csv = 'email,created_at\n' + subscribers.map(s => `${s.email},${s.created_at}`).join('\n');

// Product CRUD (or just use Studio's Table Editor)
await sb.from('products').insert({ name: 'New Ball', slug: 'new-ball', sku: 'SS-NEW', price: 5900, description: '...', stock: 20 });
await sb.from('products').update({ stock: 15 }).eq('id', productId);
await sb.from('products').delete().eq('id', productId);

// Customer's own order history (logged-in, non-admin)
const { data: myOrders } = await sb.from('orders').select('*, order_items(*)').order('created_at', { ascending: false });
// RLS automatically restricts this to the logged-in user's own orders

// Submit a product review (logged-in customer)
await sb.from('reviews').insert({ product_id: productId, user_id: userId, name: 'Ali K.', role: 'Customer', rating: 5, comment: 'Great ball!' });

// Product image upload (admin)
const { data } = await sb.storage.from('product-assets').upload(`images/${file.name}`, file);
const { data: { publicUrl } } = sb.storage.from('product-assets').getPublicUrl(data.path);
// then: await sb.from('products').update({ images: [...existingImages, publicUrl] }).eq('id', productId);
```

## Country data for visitor analytics

The original Express version read a CDN-set header (`cloudfront-viewer-country`). Supabase's own
edge network doesn't set an equivalent header today. `track-pageview/index.ts` checks for
`x-country` first, so if you later put the site behind Cloudflare or another CDN that sets a
viewer-country header, forward it as `x-country` and country breakdowns will start populating
automatically — no code change needed beyond that.
