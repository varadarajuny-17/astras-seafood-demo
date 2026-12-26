# DemoStore Fresh Seafood — Deployment Guide

Interactive demo by **Astras AI**. A single file (`index.html`) with all product photos
embedded inside it — no `images/` folder, no build step, no server code.
It works by double-clicking it, and on any static hosting.
Customer Website, Mobile App Preview and Admin Dashboard are all in the same
page and share one live state, so an order placed as a customer appears in
Admin instantly, and changing its status in Admin updates customer tracking.

Demo coupons: `FRESH20` (20% off) and `SEAFOOD10` (10% off).
Use the **Reset Demo** button (top right) before each client meeting to restore
the sample products and orders.

---

## Option 1 — Vercel (recommended)

### A. No-code route: GitHub + Vercel dashboard

1. Create a free account at [vercel.com](https://vercel.com) (sign in with GitHub).
2. Create a GitHub repository (for example `seafood-delivery-demo`) and put
   **`index.html` at the root of the repo** — not inside a folder. That one file
   is the whole demo, photos included; no images folder is needed.
   You can also add `vercel.json` and this README; they do no harm.
3. In Vercel, click **Add New → Project**.
4. **Import** your GitHub repository.
5. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
6. Click **Deploy**. In about a minute you get a live link like
   `seafood-delivery-demo.vercel.app` — that link is already safe to show clients.
7. To update the demo later, edit `index.html` in the repo and push/commit;
   Vercel redeploys automatically.

### B. Vercel CLI route (from your computer)

```bash
npm i -g vercel
cd path/to/this/folder
vercel --prod
```

Follow the prompts (log in, link or create the project). The command prints
your live production URL when it finishes.

### C. Connect your own subdomain: demo.astrasai.in

1. In Vercel, open your project → **Settings → Domains**.
2. Type `demo.astrasai.in` and click **Add**.
3. Vercel shows you a **CNAME record** to create (a name/host and a value/target,
   typically pointing to `cname.vercel-dns.com` — always use the exact value
   Vercel shows on that screen).
4. Go to wherever `astrasai.in` DNS is managed (your domain registrar or
   Cloudflare), open DNS records, and add:
   - **Type:** CNAME
   - **Name/Host:** `demo`
   - **Value/Target:** the value Vercel showed you
   - **TTL:** Auto / default
5. Back in Vercel, wait for the domain to show a green **Valid Configuration**
   (usually a few minutes, sometimes up to a few hours). Vercel adds the HTTPS
   certificate automatically.
6. Open `https://demo.astrasai.in` — your demo, under your own brand.

Tip: send clients the `demo.astrasai.in` link on WhatsApp. It looks like your
own product, because it is.

---

## Option 2 — Netlify (alternative)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag this whole folder (or the zip) onto the page.
3. Netlify gives you a live link immediately. To use `demo.astrasai.in`,
   open **Site settings → Domain management → Add custom domain**, then add
   the CNAME record Netlify shows you at your registrar, same as step C above.

---

## Editing the demo for a client

Everything lives in `index.html`. Open it in any text editor (VS Code is fine):

- **Brand name:** search for `DemoStore` and replace with the client's name.
  Also update the page `<title>` near the top.
- **Badge:** search for `Interactive Demo by Astras AI` to change or remove it.
- **Products & prices:** find `function seedProducts()` in the script near the
  bottom. Each product is one line — edit `name`, `weight`, `price`, `mrp`,
  `rating`, `stock` and `desc`. Add or delete lines to change the catalogue.
  Keep the commas between lines.
- **Sample orders:** find `function seedOrders()` just below the products.
- **Coupons:** find `var COUPONS` to change codes and discount percentages.
- **Free-delivery limit:** find `var FREE_ABOVE = 999`.
- **City:** search for `Bengaluru` and replace with the client's city.
- **Photos:** product and hero photos are embedded in `index.html` (search for
  `var IMAGES`), so there is no separate images folder to upload or keep in sync.

After editing, if the demo was opened before in your browser, click
**Reset Demo** once so the new sample data loads (the demo remembers its
state in the browser between visits).

---

## Notes

- This is a front-end demo: checkout, Razorpay and delivery partners are
  simulated. No real payment is taken and no order leaves the browser.
- Cart, orders and stock are stored in the visitor's own browser
  (localStorage). Each client who opens the link gets a fresh demo.
- The only external request is Google Fonts; if it cannot load, the page
  falls back to clean system fonts and still works fully.
