# BASHAYAR Admin OS

One Node server (no dependencies, Node 18+) that serves the website, the admin at **/admin/**, and the API.
Content lives in `data/db.json` (+ `data/uploads/`). Back this folder up.

## Run
```
node server.js
```
First start prints a one-time admin password (or set `ADMIN_EMAIL` / `ADMIN_PASSWORD`). Change it in **Admin → Settings**.

## What you can do in /admin
| Section | |
|---|---|
| **Posts** | Write with the editor, *Save as draft*, *Publish*, *Unpublish*. Set a future publish date to schedule. Drafts are never public. |
| **Work** | Projects with category + Completed / Ongoing / Submitted. |
| **Events** | Date, venue, capacity, price (0 = free), cover, bookings open/closed. |
| **Bookings** | Every reservation; confirm / cancel / delete. Capacity is enforced. |
| **Books** | Cover, price, and **per book** how readers buy: external link (Amazon etc.), on-site checkout, or both. |
| **Orders** | On-site purchases with customer + shipping address. |
| **Messages** | Contact-form inbox. |

Public pages: `index`, `work`, `writing`, `post.html?slug=…`, `events`, `books`, `contact` all read from the admin.
Pages fall back to their original HTML if the API is unreachable.

## Stripe (on-site checkout + paid events)
External book links and free events work with no setup. For card payments:
1. Stripe Dashboard → API keys → copy the **secret key**.
2. Add a webhook endpoint `https://YOURDOMAIN/api/stripe-webhook` with events `checkout.session.completed` and `checkout.session.expired`; copy its **signing secret**.
3. Set environment variables:
```
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
SITE_URL=https://bashayar.com
SHIP_COUNTRIES=US,GB,SG        # optional: countries for physical-book shipping
```
Use `sk_test_...` first and a Stripe test card (4242 4242 4242 4242). Orders/bookings only become **paid/confirmed** when the webhook arrives.

## Deploy
GitHub Pages **cannot** run this (it is static only). Use any Node host with a **persistent disk** (Render, Railway, Fly.io, a VPS):
- Start command `node server.js`; mount the disk and set `DATA_DIR=/path/to/disk` so the database and uploads survive redeploys.
- Point bashayar.com at the host and serve over HTTPS (needed for secure cookies and Stripe).
- Optional: keep the static site on Pages and the API elsewhere — add `<meta name="api-base" content="https://api.example.com">` to each page's `<head>` and set `CORS_ORIGIN=https://bashayar.com`. (The admin must then be opened on the API host.)

## Notes
- Seeded content: your 8 work items (published), the "Rest is not a reward" essay (published) and 5 placeholder posts as **drafts** to write and publish.
- Security: scrypt-hashed password, HttpOnly SameSite=Strict session cookie, login rate-limiting, pasted HTML is stripped of scripts/handlers, uploads limited to images.
- Not included yet: email notifications for bookings/orders/messages, refunds (do these in Stripe), multiple admin users.
