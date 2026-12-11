# Olympia Muse — accounts, admin & orders setup

The site stays plain HTML. Accounts, products, favourites, measurements and orders live in
**Supabase** (free plan is enough). New-order emails go out through **Resend** (free plan).

| Page | Who | What |
|---|---|---|
| `OlympiaMuse.html` | everyone | shop; cards, prices and photos come from the database |
| `item.html?p=<code>` | everyone | product page, ♡ favourite button |
| `account.html` | customers | log in / register, favourites, measurements, orders, saved address |
| `pay.html?order=OM-1001` | customers | opens in a new tab after ordering: IRIS / bank details |
| `admin.html` | admins | orders (confirm payment, shipped, cancel) and products (add, edit, photos, hide, delete) |

Until step 3 is done the shop shows the products from `products.js` and works as before (orders are not sent).

---

## 1. Create the Supabase project
1. Sign up at <https://supabase.com> → **New project** (region: *Central EU (Frankfurt)*). Keep the database password somewhere safe.

## 2. Create the database
1. Dashboard → **SQL Editor** → **New query**.
2. Paste the whole of [`supabase/schema.sql`](supabase/schema.sql) → **Run**.

## 3. Connect the site
1. Dashboard → **Project Settings → API**. Copy **Project URL** and the **anon public** key.
2. Paste them into [`js/config.js`](js/config.js) (`supabaseUrl`, `supabaseAnonKey`).
   The anon key is meant to be public; the database rules decide what each visitor may do.
3. In the same file fill in your **IRIS phone** and **IBAN / bank / account holder** when you have them.

## 4. Login emails & addresses
Dashboard → **Authentication → URL Configuration**:
- **Site URL**: the address where the site is published, e.g. `https://jimhal.github.io/ProjectOlympianMuse/OlympiaMuse.html`
- **Redirect URLs**: add `https://jimhal.github.io/ProjectOlympianMuse/account.html*`
  (and `http://127.0.0.1:5500/*` if you test locally with VS Code *Live Server*).

**Required before customers can register or reset passwords:** Supabase's built-in email sender only
delivers to the members of your Supabase organisation (not to customers) and only a few per hour. Set
**Authentication → Emails → SMTP Settings** to Resend's SMTP (host `smtp.resend.com`, port `465`,
user `resend`, password = your Resend API key) so sign-up and password emails always arrive.

### Greek texts for the account emails
Dashboard → **Authentication → Emails → Templates**. Replace the default English texts:

**Reset Password** — Subject: `Νέος κωδικός για την Olympia Muse`
```html
<h2>Ορισμός νέου κωδικού</h2>
<p>Γεια σου! Ζήτησες νέο κωδικό για τον λογαριασμό σου στην Olympia Muse.</p>
<p><a href="{{ .ConfirmationURL }}">Πάτησε εδώ για να ορίσεις νέο κωδικό</a></p>
<p>Ο σύνδεσμος ισχύει για 1 ώρα και μπορείς να τον ανοίξεις από υπολογιστή ή κινητό.
Αν δεν το ζήτησες εσύ, αγνόησε αυτό το email — ο κωδικός σου δεν αλλάζει.</p>
<hr><p style="color:#888">Hi! Click the link above to set a new password for your Olympia Muse account (valid for 1 hour).
If you didn't ask for this, ignore this email.</p>
```

**Confirm signup** — Subject: `Επιβεβαίωσε τον λογαριασμό σου στην Olympia Muse`
```html
<h2>Καλώς ήρθες στην Olympia Muse!</h2>
<p><a href="{{ .ConfirmationURL }}">Πάτησε εδώ για να επιβεβαιώσεις το email σου</a></p>
<hr><p style="color:#888">Welcome! Click the link above to confirm your email.</p>
```

## 5. Make yourself admin
1. Open `account.html` on the site → **Create account** → confirm the email.
2. SQL Editor → run (with your email):
   ```sql
   update public.profiles set role = 'admin' where email = 'you@example.com';
   ```
3. Open `admin.html` → **Products** → **Import products from products.js**. From now on edit products there.

To remove an admin: `update public.profiles set role = 'client' where email = '...';`

## 6. New-order email to the admin (and so to the admin's phone)
1. **Resend** (<https://resend.com>) → **Domains** → add `olympiamuse.gr` (region *Ireland*).
   Add its DNS records at Papaki (already done: `resend._domainkey` TXT, `rsend` and `send` CNAMEs).
   Keep **Enable receiving** off — it would replace the domain's existing mail (MX).
2. Resend → **API Keys** → create `olympiamuse-orders` (Sending access, domain `olympiamuse.gr`).
   The key is shown only once. (A separate key, `olympiamuse-site`, is used by Supabase SMTP — don't delete it.)
3. Supabase → **Edge Functions** → **Deploy a new function** → *Via Editor* → name `notify-order`,
   paste [`supabase/functions/notify-order/index.ts`](supabase/functions/notify-order/index.ts) → **Deploy**.
   Then the function → **Details** → switch **Verify JWT with legacy secret** *off* → **Save changes**.
   (Safe: the function only re-reads the order from the database and emails each order once.)
   To change the code later: the function → **Code** → paste the new version → **Deploy updates**.
4. **Edge Functions → Secrets** → add:
   - `RESEND_API_KEY` = the `olympiamuse-orders` key
   - `ADMIN_EMAIL` = where orders should go (several: comma separated)
   - `FROM_EMAIL` = `Olympia Muse <orders@olympiamuse.gr>`
   - `SITE_URL` = `https://www.olympiamuse.gr` (adds an "open admin" link)
5. **Integrations → Database Webhooks** → **Create a new hook**:
   name `new_order`, table `orders`, events **Insert** only, type **Supabase Edge Functions**,
   method POST, function `notify-order`. No auth header needed. **Create webhook**.
6. Install the Gmail (or your mail) app on the admin's phone with notifications on — every order then
   pops up on the phone too.
7. If an email doesn't arrive: Edge Functions → `notify-order` → **Logs**.

## 7. Publish (done)
GitHub Pages from `master` / root, custom domain `www.olympiamuse.gr` (DNS at Papaki: 4 × A records to
`185.199.108–111.153`, `www` CNAME to `jimhal.github.io`), **Enforce HTTPS** on.
Supabase → Authentication → URL Configuration: Site URL `https://www.olympiamuse.gr`,
Redirect URLs `https://www.olympiamuse.gr/*` and `https://olympiamuse.gr/*`.

---

## How an order flows
1. The customer fills the basket. At checkout they must be logged in (the basket waits while they log in or register).
2. **Place order** → the server checks every product, size and colour, calculates the total from the database
   prices (the browser can't change them), and gives an order number like `OM-1001`.
3. A new tab opens with the IRIS or bank details, the amount and the order number to use as the payment reference.
4. The admin gets the email with items, address and the customer's saved measurements.
5. When the money shows in the bank, the admin opens **admin.html → Orders** → **✓ Payment received**.
   The customer sees *Confirmed* under **My account → Orders**. Later: **Shipped**.

## Security notes
- Customers can only read their own profile, favourites and orders, and can't change their role.
- Only admins can change products, upload photos, or see and update all orders.
- Orders can only be created through `place_order()`, which works out prices on the server.
