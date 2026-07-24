# Setup & Deployment Guide

Follow these steps in order. Everything here uses Supabase's free tier (500MB database, 1GB
storage, 2GB egress/month, 500K Edge Function invocations/month — plenty for a small store) plus
Resend's free email tier — no credit card required for either.

---

## 1. Create your Supabase project

1. Go to [supabase.com](https://supabase.com) → sign up → **New Project**.
2. Name it (e.g. `soccer-sphere`), set a database password (save it somewhere safe), pick a
   region close to Pakistan (e.g. Singapore).
3. Wait ~2 minutes for provisioning.
4. Go to **Settings → API** and copy down three values you'll need repeatedly:
   - **Project URL** (`https://xxxxx.supabase.co`)
   - **anon public key**
   - **service_role key** (⚠️ secret — never put this in frontend code)

---

## 2. Install the Supabase CLI

```bash
npm install -g supabase
supabase login
```

From the project root (the folder containing `supabase/`):

```bash
supabase link --project-ref YOUR-PROJECT-REF
```

(`YOUR-PROJECT-REF` is the subdomain part of your Project URL, e.g. `xxxxx` from
`https://xxxxx.supabase.co`.)

---

## 3. Run the database migrations

This creates every table, RLS policy, function, and seeds your 14 products:

```bash
supabase db push
```

This runs all 8 files in `supabase/migrations/` in order (`0001` through `0008`). If you'd rather
run them manually, open **Supabase Studio → SQL Editor** and paste each file's contents in order,
oldest first.

**Verify it worked:** Studio → Table Editor → you should see `products` with 14 rows, `reviews`
with matching rows, plus `orders`, `order_items`, `profiles`, `contact_messages`, `subscribers`,
`page_views`.

---

## 4. Set up Storage

Migration `0005` already created the `product-assets` bucket and its policies — nothing more to
do here unless you want to upload new product photos, which you can do directly in **Studio →
Storage → product-assets**, or programmatically via `supabase-js`'s `.storage.from('product-assets').upload(...)`.

---

## 5. Create your admin account

Supabase Auth owns user creation — there's no automatic seed script for this (see the comment in
`0006_admin_bootstrap.sql` for why). Two steps:

1. **Studio → Authentication → Users → Add User** — enter your email and a password.
2. **Studio → SQL Editor**, run (with your real email):
   ```sql
   update profiles set role = 'admin'
   where id = (select id from auth.users where email = 'you@example.com');
   ```

You can now log in as admin from any Supabase-Auth-aware client (e.g. `supabase.auth.signInWithPassword(...)`).

---

## 6. Set up email (Resend)

1. Go to [resend.com](https://resend.com) → sign up free (no card).
2. **API Keys → Create API Key** → copy it.
3. Under **Domains**, either verify your own domain (best deliverability) or just use the
   sandbox `onboarding@resend.dev` sender for testing — no setup required, but it can only email
   the address you signed up with until you verify a domain.

---

## 7. Set Edge Function secrets

Every Edge Function reads its configuration from secrets, not a `.env` file (there is no server
to load one on) — set them once via the CLI:

```bash
supabase secrets set \
  ALLOWED_ORIGINS="https://your-frontend.netlify.app,http://localhost:5173" \
  RESEND_API_KEY="re_your_resend_key" \
  EMAIL_FROM="Soccer Sphere <onboarding@resend.dev>" \
  STORE_NOTIFICATION_EMAIL="you@example.com" \
  COD_RATE="0" \
  FREE_DELIVERY_THRESHOLD="2500" \
  DELIVERY_FEE="149" \
  TAX_RATE="0.0"
```

`SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are injected automatically into every Edge
Function by Supabase — you don't set those yourself.

---

## 8. Deploy the Edge Functions

```bash
supabase functions deploy checkout
supabase functions deploy order-lookup
supabase functions deploy contact
supabase functions deploy newsletter
supabase functions deploy track-pageview
```

Each becomes reachable at:
```
https://YOUR-PROJECT-REF.supabase.co/functions/v1/<function-name>
```

**Verify it worked:**
```bash
curl https://YOUR-PROJECT-REF.supabase.co/functions/v1/contact \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","message":"Hello"}'
```
Should return `{"success":true,...}` and you should see a row appear in the `contact_messages`
table, plus an email land at your `STORE_NOTIFICATION_EMAIL`.

---

## 9. Connect the frontend

Open `soccer-sphere-site/supabase-client.js` and `checkout-api.js`, and fill in the two constants
at the top:

```js
const SUPABASE_URL = 'https://YOUR-PROJECT-REF.supabase.co';
const SUPABASE_ANON_KEY = 'your-anon-public-key';
```

(The anon key is safe to publish — it only grants what your RLS policies allow, same as any
public API key in a Supabase project.)

---

## 10. Deploy the frontend

Nothing about frontend hosting changes from before — it's still a static site. If you're using
Netlify (as set up previously): push these two updated files (`index.html`, `product.html`) plus
the two new files (`supabase-client.js`, `checkout-api.js`) to your `soccer-sphere-site` GitHub
repo, and Netlify redeploys automatically. `products-data.js` can be deleted — it's no longer
referenced anywhere.

Then go back to **Supabase Studio → Authentication → URL Configuration** and add your live
Netlify URL to the allowed redirect URLs, and re-run step 7's `ALLOWED_ORIGINS` secret with your
real production URL if you haven't already.

---

## 11. Sanity checklist

- [ ] Visiting your live site shows all 14 products loading (a brief blank showcase grid on
      first load is normal — that's the Supabase fetch)
- [ ] Adding items to cart and opening checkout works exactly as before
- [ ] Placing an order returns a real success screen (not instant — there's a genuine network
      round-trip now) and a row appears in `orders`/`order_items`
- [ ] An email lands at your `STORE_NOTIFICATION_EMAIL` within a few seconds of ordering
- [ ] Placing an order for more units than in stock returns a clear "not enough stock" error
      (test this — it's the atomic stock check working)
- [ ] Logging in as admin, then running `select * from admin_overview;` in the SQL editor shows
      real numbers
- [ ] Logging in as admin, then querying `admin_overview` via `supabase-js` from a browser
      console (not SQL editor) also works, but a non-admin session gets an empty result, not an
      error and not real data

See `TESTING-GUIDE.md` for a fuller test pass.
