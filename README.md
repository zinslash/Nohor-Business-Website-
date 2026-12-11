# Nohor · নহর

A small online shop for thrifted sarees. Customers browse one-of-a-kind pieces, add them to a bag, and check out with **Cash on Delivery**. The owner manages listings and orders from a private `/admin` page.

Built with **Next.js 14 (App Router)**, **Supabase** (database, auth, photo storage), and **Resend** (order emails). Deployed on **Vercel**.

---

## Features

**Storefront**
- Browse sarees with category filters (Silk, Katan, Jamdani, Cotton, Georgette, Chiffon, Other)
- Product pages with photos, price, original price, colour, condition and description
- Sold items stay visible with a "Sold" tag but can't be added to the bag
- Shopping bag with Cash on Delivery checkout
- Delivery fee by zone: **৳80 inside Dhaka**, **৳150 outside Dhaka**

**Orders**
- Order is saved to the database (permanent record)
- Confirmation email sent to the customer and a notification email to the owner
- Policy note shown at checkout: advance is non-refundable, no cancellations or returns

**Admin (`/admin`)**
- Email + password sign-in (Supabase Auth)
- Add, edit and delete listings, with photo upload straight from a phone gallery
- Toggle a listing between Available and Sold
- Orders tab: order number, customer details, items, total, and status (new / done / cancelled)

---

## Project structure

```
app/
  page.js                      Home / shop grid
  layout.js                    Fonts and site metadata
  globals.css                  Styles
  product/[id]/page.js         Product detail page
  admin/page.js                Owner dashboard (listings, add/edit, orders)
  api/send-order-email/route.js  Sends emails through Resend
components/
  Cart.js                      Bag + checkout form
  Chrome.js                    Header / footer
lib/
  site.js                      Store name, phone, social links, categories
  supabase.js                  Supabase client + photo upload helper
public/logo.jpg
supabase-setup.sql             Tables, security rules, photo bucket
supabase-migration-delivery.sql  Adds delivery_zone and delivery_fee to orders
supabase-migration-email.sql     Adds customer_email to orders
```

---

## Getting started

### 1. Install

```bash
npm install
```

### 2. Environment variables

Create a `.env.local` file in the project root (never commit it):

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-publishable-key
RESEND_API_KEY=re_xxxxxxxx
OWNER_EMAIL=you@example.com
```

| Variable | Required | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase publishable (anon) key |
| `RESEND_API_KEY` | For emails | If missing, orders still save; emails are skipped |
| `OWNER_EMAIL` | For emails | Where new-order notifications go |

The same variables must be added in **Vercel → Project → Settings → Environment Variables**.

### 3. Set up the database

In Supabase → **SQL Editor**, run these in order:

1. `supabase-setup.sql`
2. `supabase-migration-delivery.sql` (only if your `orders` table was created before delivery fees were added)
3. `supabase-migration-email.sql` (only if your `orders` table was created before customer email was added)

> A fresh run of `supabase-setup.sql` already includes the columns from both migrations, so the migrations are only for older databases.

### 4. Create the owner login

Supabase → **Authentication → Users → Add user → Create new user**. Enter your email and a strong password and turn **Auto Confirm User** ON. This is the only account that can manage listings and orders.

### 5. Run locally

```bash
npm run dev
```

Open http://localhost:3000, and http://localhost:3000/admin for the dashboard.

---

## Customising the store

Everything shown across the site lives in `lib/site.js`:

```js
export const STORE_NAME = "Nohor";
export const PHONE = "01731424794";       // shown to customers
export const WHATSAPP = "8801731424794";  // country code, no + or spaces
export const INSTAGRAM = "nohorr_";       // without @
export const FACEBOOK = "Nohorr.bd";
export const CATEGORIES = ["All", "Silk", "Katan", ...];
```

Delivery fees are set in `components/Cart.js` (inside Dhaka ৳80, outside ৳150).

---

## Day-to-day use

**Add a saree:** go to `/admin` → sign in → **Add saree** → upload photos, fill in name, price, category and condition → **Add listing**.

**Mark as sold:** `/admin` → **Listings** → click the green **Available** button. It turns red and shows **Sold**.

**Handle orders:** `/admin` → **Orders**. Tap the phone number to call the customer, then mark the order **done** or **cancelled**.

---

## Deploying

1. Push the code to a private GitHub repository (do **not** include `.env.local`)
2. Import the repo in **Vercel**
3. Add the environment variables above
4. Deploy. Later pushes to the main branch redeploy automatically

### Emails and your own domain

Emails currently send from Resend's shared address (`onboarding@resend.dev`). Once you have your own domain, verify it in Resend and update the `FROM` value in `app/api/send-order-email/route.js`.

---

## Important: the `place_order` function

Checkout calls a Supabase database function named `place_order` (see `components/Cart.js`), but **it is not defined in any of the included SQL files**. If it only exists in your live Supabase project, a fresh setup will fail at checkout with "Couldn't save your order."

To fix this, copy the function's SQL from your Supabase project (**Database → Functions → place_order**) into `supabase-setup.sql` so the repo can rebuild the database from scratch. It should accept these parameters and return the new order number:

`p_customer_name`, `p_customer_email`, `p_phone`, `p_address`, `p_note`, `p_items`, `p_delivery_zone`, `p_delivery_fee`, `p_total`

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Couldn't load the shop" | Supabase env vars are missing or wrong. Check them, then redeploy on Vercel |
| Can't sign in to `/admin` | The user wasn't created with **Auto Confirm User** ON. Delete and recreate it |
| Photo upload fails | Re-run `supabase-setup.sql` (the storage bucket section may not have run) |
| "Couldn't save your order" | The `place_order` function is missing in Supabase (see above) |
| No order emails | `RESEND_API_KEY` or `OWNER_EMAIL` not set, or Resend rejected the send. Check Vercel function logs |
| Site shows an old version | Vercel takes about a minute to rebuild. Check **Deployments** |

---

## Costs

Free at small-shop scale: Supabase free tier (500 MB database, 1 GB photos), Vercel free tier, GitHub, and Resend's free tier. A custom domain such as `nohor.com.bd` costs roughly $10–15 per year.

---

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Run the production build |
