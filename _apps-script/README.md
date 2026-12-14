# Starhome booking system — Google Apps Script

This folder is **not published** on starhomecleaners.co.za (GitHub Pages skips folders that start with `_`).
It's kept here so the website and its booking backend live in one place.

| File | What it is |
|---|---|
| `Code.gs` | Backend: bookings, Google Calendar sync, emails & reminders, quotes, iK Pay links, staff, clients, admin logins, client portal API |
| `Admin.html` | Admin app — Calendar · Quotes · Clients · Staff · Alerts (email + password login) |
| `Portal.html` | Client portal "My Starhome" — book, reschedule, cancel, accept quotes (phone + PIN) |
| `appsscript.json` | Project settings (Johannesburg time zone, Web app access) |

## How the website connects

- `../starhome-config.js` holds the Web app URL (`window.STARHOME_APP_URL`).
- `../index.html` laundry booking form and `../book.html` / `../book.js` cleaning calculator post every booking to it.
- "My Account", "Client login" and "Staff login" links open `?page=portal` / `?page=admin`.
- The admin can create an iK Pay link from an accepted or booked quote. The API key is used only by Apps Script; payment completion must still be confirmed in the iKhokha dashboard.

## Setup (once)

1. New Google Sheet → **Extensions → Apps Script**.
2. Paste `Code.gs` (set `ADMIN_EMAIL`). Add HTML files named **Admin** and **Portal** and paste the two `.html` files.
3. Run `setup` → approve permissions.
4. In Apps Script **Project Settings → Script properties**, add `IKHOKHA_APP_ID` and `IKHOKHA_APP_KEY` using fresh credentials from iKhokha. Keep the key out of the website files and never share it in chat.
5. **Deploy → New deployment → Web app** · Execute as **Me** · Access **Anyone** → copy the `/exec` URL.
6. Put that URL in `CONFIG.WEB_APP_URL` (Code.gs) **and** in `../starhome-config.js`, then **Deploy → Manage deployments → ✏️ → New version**.
7. Reload the Sheet → **Starhome → Set / reset an admin login**.

To create a link, open an accepted or booked quote in the admin app and choose **Create iK Pay link**. The generated link is saved on the quote and can be copied to the customer. If the quote amount needs to change after link creation, create a new quote; the existing iKhokha link cannot be cancelled by this site.

## Updating the code

Edit here → paste into the Apps Script editor → **Deploy → Manage deployments → ✏️ → New version**.
The live Web app only runs the published version.
