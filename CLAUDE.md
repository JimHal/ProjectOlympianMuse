# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Olympia Muse — a small Greek activewear shop. Plain static HTML/CSS/JS (no build step, no package manager, no tests, no linter) served by **GitHub Pages** from `master` at `www.olympiamuse.gr` (`CNAME`). Accounts, products, favourites and orders live in **Supabase**; new-order emails go through **Resend**. `SETUP.md` is the owner-facing setup guide (Supabase dashboard steps, email templates, webhook, DNS) — keep it in sync when changing backend behaviour.

## Development

- Run locally by serving the folder statically (the owner uses VS Code *Live Server*, `http://127.0.0.1:5500`, which is an allowed Supabase redirect URL). Opening files via `file://` breaks auth redirects.
- `.vscode/settings.json` sets `git.postCommitCommand: push` — **committing from VS Code pushes to `master`, which deploys the live site immediately.**
- Supabase changes are not deployed from this repo: `supabase/schema.sql` is pasted into the dashboard SQL Editor, and `supabase/functions/notify-order/index.ts` is pasted into the dashboard edge-function editor. Keep `schema.sql` idempotent (`create ... if not exists`, `create or replace`, `drop policy if exists`) so it can be re-run whole.

## Architecture

**Pages** — each HTML file is self-contained (its own inline `<style>` and page script):
- `OlympiaMuse.html` — the shop (home); `index.html` just redirects to it.
- `item.html?p=<id>` — shared product page (basket, favourites). `leggings.html` is a redirect kept for old links; `product-detail.html` is an unreferenced legacy page.
- `account.html` (login/register/password reset, favourites, measurements, orders, address; supports `?next=` return), `pay.html?order=OM-xxxx` (payment instructions), `admin.html` (orders + product management). These three share `css/app.css`.

**Script load order on every page matters** (documented at the top of `js/backend.js`):
supabase-js UMD (CDN) → `js/config.js` → `products.js` → page's `window.I18N` texts → `i18n.js` → `js/backend.js` → page script.

**Shared globals:**
- `window.OM_CONFIG` (`js/config.js`) — Supabase URL + publishable anon key (public by design; RLS protects data) and IRIS/bank payment details.
- `window.OM` (`i18n.js`) — Greek (default) / English. Markup uses `data-i18n`, `data-i18n-html`, `data-i18n-attr="attr:key; ..."`, `data-set-lang`; JS uses `OM.t(key)`, `OM.pick({el,en})`, and re-renders on the `langchange` event. Choice persists in `localStorage['om-lang']`; `?lang=en|el` overrides. All user-facing text must be provided in both `el` and `en`.
- `window.OMDB` (`js/backend.js`) — the only data layer: `user`, `profile`, `products`, `favorites`, `setFavorite`, `placeOrder`, `uploadImage`, `errorText`, `loginUrl`, `updateHeader`, `money`, `esc`. Header elements with `data-account-link` / `data-account-label` auto-update.
- `window.PRODUCTS` (`products.js`) — seed/fallback catalogue (format documented in the file header). `OMDB.products()` reads the `products` table and falls back to this when Supabase isn't configured, errors, or the table is empty. Once the DB has products, admins edit them in `admin.html` (which can import from `products.js`).

**Graceful degradation:** if `OM_CONFIG` is empty, `OMDB.enabled` is false — the shop still renders from `products.js`, but login, favourites and ordering are off.

**Data model / security (`supabase/schema.sql`):** tables `profiles` (role `client`/`admin`, auto-created by `handle_new_user` trigger), `products` (id, price, active, sort, plus `data` jsonb holding names/sizes/colors/panels), `favorites`, `orders`; storage bucket `product-images` (admin write, public read). RLS: users see only their own rows; `is_admin()` gates admin access. Orders can **only** be created via the `place_order(p_items, p_customer, p_payment)` security-definer RPC, which re-validates products/sizes/colours and computes prices server-side — never trust or send client prices. It raises coded errors (`login_required`, `unavailable:<id>`, `bad_size`, `bad_color`, `empty_basket`, ...) that `OMDB.errorText` maps to translated messages; add a mapping there when adding a new error code.

**Order flow:** basket in `localStorage['olympian-muse-basket']` → login required at checkout → `place_order` returns `{order_number, total}` → `pay.html` opens in a new tab → DB webhook on `orders` INSERT calls the `notify-order` edge function, which re-reads the order (doesn't trust the payload), emails admins via Resend and marks it notified so it's sent once → admin marks payment received / shipped in `admin.html` (`orders_status_stamp` trigger timestamps status changes).

**Auth:** supabase-js uses `flowType: 'implicit'` deliberately so confirm/reset email links work when opened on a different device than the one that requested them.

## Conventions

- Escape any DB/user-provided string inserted into HTML with `OMDB.esc` (and `esc` in the edge function).
- Format prices with `OMDB.money` (EUR, locale follows language).
- Code comments and docs are written in plain English for a non-developer owner; UI copy is primarily Greek.
