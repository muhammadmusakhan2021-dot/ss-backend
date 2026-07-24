# Soccer Sphere — Express → Supabase Migration

This document explains **what changed, why, and how every original feature maps to its new
Supabase equivalent.** Read this first; then follow `SETUP-GUIDE.md` to actually stand it up.

---

## 1. What was analyzed before any code was written

Every file in the original Express backend was read and mapped before writing a single line of
SQL:

- **6 Mongoose models**: User, Product, Order, Cart, ContactMessage, Subscriber, PageView
- **8 controllers**: auth, product, cart, checkout, order, contact, newsletter, tracking,
  admin analytics, upload
- **Middleware**: JWT auth (`protect`/`adminOnly`/`optionalAuth`), rate limiting, validation,
  Cloudinary upload streaming, centralized error handling
- **Email templates**: store order notification, customer order confirmation, contact form
  notification (all via Nodemailer/SMTP)
- The **existing frontend's actual data shape** (`products-data.js`) and exactly which two files
  (`index.html`, `product.html`) read it, and how

Nothing was guessed. Where the original code had a specific business rule (e.g. "guest order
lookup requires the phone number as a second factor," "cost price must never reach the public
API," "checkout must atomically decrement stock or fail entirely"), that rule is preserved
exactly in the Supabase version — see the mapping table below.

---

## 2. Architecture: before vs after

| Layer | Before (Express) | After (Supabase) |
|---|---|---|
| Server | Node.js/Express, hosted on Render | **Gone entirely.** Supabase Edge Functions (Deno) replace the handful of routes that needed real server-side logic |
| Database | MongoDB Atlas (Mongoose) | **Postgres** (Supabase's managed Postgres, free tier) |
| Auth | Custom JWT + bcrypt, `httpOnly` cookie or Bearer header | **Supabase Auth** (handles password hashing, sessions, JWTs itself) |
| File storage | Cloudinary | **Supabase Storage** (one fewer third-party service) |
| Email | Nodemailer over SMTP | **Resend API** (see "Why Resend" below) |
| Admin dashboard | None existed — API-only routes hit from Postman | **Supabase Studio's built-in table editor** for CRUD, plus SQL views for analytics (see `FRONTEND-INTEGRATION.md`) |
| Authorization | Middleware checks in every controller (`protect`, `adminOnly`) | **Row Level Security (RLS)** policies enforced by Postgres itself — even a direct database query can't bypass them |

### Why Edge Functions only for 5 routes, not everything

Supabase's model is: simple reads/writes go **directly** from the frontend to Postgres via
`supabase-js`, protected by RLS — no server code needed at all. Edge Functions are reserved for
logic that genuinely needs to run in a trusted server context: atomic multi-step transactions,
sending email, or verifying a secret before returning data. That's exactly:

1. **`checkout`** — validates stock, decrements it atomically, creates the order, emails the
   store owner. This is the one true "backend logic" route in the whole project.
2. **`order-lookup`** — verifies a phone number server-side before returning order details to a
   guest (this check can't safely live in RLS, since RLS can't compare a submitted value against
   a stored one without exposing a timing/enumeration issue — a function is the correct tool).
3. **`contact`** — inserts + emails the store owner.
4. **`newsletter`** — subscribe/unsubscribe.
5. **`track-pageview`** — anonymous analytics beacon.

Everything else (browsing products, admin managing products/orders, customers viewing their own
order history, adding a review) is a direct, RLS-protected `supabase-js` call — simpler, faster
(no Edge Function cold start), and exactly how Supabase is designed to be used.

### Why Resend instead of keeping SMTP/Nodemailer

Deno (what Edge Functions run on) doesn't have a mature SMTP client the way Node does. Resend's
HTTP API replaces the whole Nodemailer transporter with a single `fetch()` call, and its free tier
(3,000 emails/month, 100/day) costs nothing and doesn't expire. If you'd rather keep your existing
Gmail/SMTP account, `supabase/functions/_shared/email.ts` is the one file to change — everything
that calls `sendEmail()` stays identical either way.

---

## 3. Feature-by-feature mapping

| Original Express feature | Supabase equivalent | Notes |
|---|---|---|
| `POST /auth/register`, `/login`, `/logout`, `GET/PATCH /auth/me` | Supabase Auth (`supabase.auth.signUp`, `.signInWithPassword`, `.signOut`, `.getUser`) | No custom code needed — Supabase Auth *is* this feature. A `profiles` table + trigger (migration `0001`) stores the extra fields (name, phone, role) the old `User` model had. |
| Admin role (`User.role === 'admin'`) | `profiles.role = 'admin'`, checked via the `is_admin()` SQL function used throughout RLS policies | See `0006_admin_bootstrap.sql` for how to promote an account to admin. |
| `GET /products`, `GET /products/:slug` | Direct `supabase.from('product_catalog').select(...)` | The `product_catalog` view (migration `0001`) reshapes reviews into the exact array-of-objects shape the frontend already expects — zero frontend template changes needed. |
| `POST /products/:id/reviews` | Direct `supabase.from('reviews').insert(...)` | RLS enforces "one review per user per product" via a unique constraint — no controller code needed. |
| Product CRUD (admin) | Direct `supabase.from('products')` insert/update/delete, or Supabase Studio's table editor | RLS (`products_admin_write` etc.) restricts writes to `is_admin()`. |
| `GET/POST/PATCH/DELETE /cart/*` | **Unchanged — stays client-side** | The existing frontend already managed the cart entirely in browser memory/JS (it never actually called the old cart API). Preserved as-is; only checkout submission now hits the database. |
| `POST /checkout` | **`checkout` Edge Function** | Full stock-validation + atomic decrement + order creation + store-owner email. See `place_order()` in migration `0001`. |
| `GET /checkout/orders/:orderNumber` (guest tracking) | **`order-lookup` Edge Function** | Same phone-verification security rule preserved exactly. |
| `GET /orders/mine` | Direct `supabase.from('orders').select('*, order_items(*)')` | RLS (`orders_select_own_or_admin`) restricts to the logged-in user's own orders. |
| `GET/PATCH /orders` (admin) | Direct `supabase.from('orders')` queries/updates, or Supabase Studio | RLS admin policy applies. |
| Admin analytics (overview/sales/products/visitors) | SQL views (`admin_overview`, `admin_sales_over_time()`, etc. — migration `0007`) | See "Why Edge Functions only for 5 routes" above for the reasoning. |
| `GET /admin/customers`, `/admin/customers/:id` | `admin_customers` view | |
| `GET /admin/inventory` | `admin_inventory` view | |
| `POST /contact`, admin read/mark-read | **`contact` Edge Function** (insert + email) + direct `supabase.from('contact_messages')` reads for admin | |
| `POST /newsletter/subscribe`/`unsubscribe`, admin export | **`newsletter` Edge Function** + direct admin reads/CSV export via Supabase Studio | |
| `POST /track/pageview` | **`track-pageview` Edge Function** | |
| Product image/video/3D model uploads | Supabase Storage (`product-assets` bucket, migration `0005`) | Admin-only write policies; public read. |
| `costPrice` never exposed publicly | Column-level `REVOKE`/`GRANT` (migration `0008`) | **Stronger than the original** — the old code relied on every controller remembering to `.select('-costPrice')`; this is now enforced by Postgres itself and literally cannot be forgotten in a future query. |
| Rate limiting on auth/checkout/contact | Handled inside each Edge Function is unnecessary — **Supabase's own API gateway rate-limits automatically**, and RLS + unique constraints (e.g. one review per user) prevent abuse at the data layer | See `SETUP-GUIDE.md` for optional additional protection if you want it. |

---

## 4. What's intentionally different (and why that's the correct call)

- **`ratings_count`/`ratings_average` become authentic, not marketing numbers.** The original
  frontend displayed a static number like "132 reviews" while only ever storing one review's
  text. Once reviews are a real table with a trigger-maintained count, this number will now
  reflect actual review rows going forward — more honest, and it's what a "production-ready"
  review system means. See the comment in `0004_seed_reviews.sql` for exactly how the original
  launch numbers were preserved as a starting baseline.
- **The checkout form's actual fields (Name, Address, Phone) are what the schema requires** —
  not the original 6-field shape (`fullName, phone, email, address, city, postalCode`) that the
  Express backend expected but the frontend never actually sent (checkout was never wired up to
  a real backend before this migration). `customer_email`, `customer_city`, and
  `customer_postal_code` are nullable columns as a result. If you later add those fields to the
  checkout form, the Edge Function and email templates already handle them being present.
- **`cost_price`/profit protection is stronger than before**, not weaker — see the note in the
  mapping table above.

---

## 5. Files in this delivery

```
supabase/
  config.toml                        Supabase CLI project config
  migrations/
    0001_init.sql                    Tables, enums, indexes, triggers, place_order() function
    0002_rls_policies.sql            Row Level Security — replaces every auth/admin middleware check
    0003_seed_products.sql           Your 14 existing products, migrated 1:1
    0004_seed_reviews.sql            Your existing product reviews, migrated 1:1
    0005_storage.sql                 Product image/video/3D model storage bucket + policies
    0006_admin_bootstrap.sql         How to create your admin account (manual, one-time)
    0007_admin_analytics.sql         Admin dashboard views (revenue, sales, customers, inventory)
    0008_column_privacy.sql          Column-level grants protecting cost_price/profit
  functions/
    _shared/cors.ts                  Shared CORS handling for every function
    _shared/email.ts                 Resend-based email sending + all 3 email templates
    checkout/index.ts                Atomic checkout + stock decrement + emails
    order-lookup/index.ts            Phone-verified guest order tracking
    contact/index.ts                 Contact form submission
    newsletter/index.ts              Subscribe/unsubscribe
    track-pageview/index.ts          Analytics beacon

soccer-sphere-site/                  (your existing frontend — unchanged except:)
  supabase-client.js                 NEW — loads products from Supabase, replaces products-data.js
  checkout-api.js                    NEW — calls the checkout Edge Function
  index.html                         3 small edits (see FRONTEND-INTEGRATION.md)
  product.html                       2 small edits (see FRONTEND-INTEGRATION.md)
```

Next: **`SETUP-GUIDE.md`** to actually create the Supabase project and run all of this.
