\# Dukaan Mitra — Bakery \& Cafe Inventory \& Sales



A single-page, offline-first shop manager for small bakeries and cafes.

Billing, ingredient/recipe inventory, expiry \& wastage, daily closing,

best-seller reports, WhatsApp bills, PIN lock and backup/restore — all in

a browser. No backend, no accounts, no data leaves the device.



\## Features



\- 🧾 \*\*Billing\*\* — one-screen POS with Cash / UPI / Card, discounts, optional customer phone for WhatsApp

\- 🍰 \*\*Menu with recipes\*\* — each menu item maps to ingredients (e.g. 1 Veg Sandwich = 2 bread + 1 cheese + 5g butter + 1 packaging)

\- 📦 \*\*Ingredient stock\*\* — FEFO batch tracking with expiry dates, low-stock alerts, purchase entry

\- 🗑️ \*\*Wastage\*\* — record expired / damaged / leftover items with cost, delete to undo

\- 📊 \*\*Closing\*\* — cash / UPI / card totals, COGS, wastage, estimated profit, cash reconciliation, day bills

\- 🏆 \*\*Best Sellers\*\* — ranked items by quantity, revenue, or profit; today / week / month / all-time

\- 📱 \*\*WhatsApp bills\*\* — one-tap pre-filled bill message, resend from history

\- 🚫 \*\*Void / Edit\*\* — void a bill (restores ingredients), edit a bill (voids original, re-deducts on save)

\- 💾 \*\*Backup / Restore\*\* — export JSON, export sales CSV, restore from file, backup reminder banner

\- 🔒 \*\*PIN lock\*\* — 4-digit PIN, recovery code for "Forgot PIN?", destructive reset fallback

\- 📴 \*\*Offline PWA\*\* — service worker caches the app shell; installable on home screen



\## Files



| File | Purpose |

|---|---|

| `index.html` | The entire app — HTML, CSS, JS in one file |

| `manifest.json` | PWA metadata for install |

| `sw.js` | Service worker — offline cache |

| `icon.svg` | App icon |

| `netlify.toml` | Netlify publish config |

| `README.md` | This file |

| `LICENSE` | MIT license |



\## Deploy



\### Netlify Drop (fastest)

1\. Drag the repo folder onto https://app.netlify.com/drop

2\. Done — you get a public HTTPS URL



\### Connect GitHub → Netlify

1\. Push this repo to GitHub

2\. Netlify → Add new site → Import from Git → select the repo

3\. Build command: \*(leave blank)\*

4\. Publish directory: `/`

5\. Deploy



\### GitHub Pages (alternative)

Settings → Pages → Source: `main` branch, `/` folder → Save.

The site will be live at `https://<username>.github.io/<repo>/`.



> Note: paths in `manifest.json` and `sw.js` use leading slashes (`/`), which

> works for a custom domain or Netlify root. On a GitHub Pages \*project\*

> site (`user.github.io/repo/`), you'll need to change those to relative

> paths (`./`). Easiest fix is to deploy on Netlify or use a custom domain.



\## First-time setup



1\. Open the site

2\. Backup tab → \*\*Load Demo Data\*\* to see a working example

3\. Replace demo data with your real ingredients and menu items

4\. Set your shop name (appears on WhatsApp bills)

5\. Set a PIN — the app shows a \*\*recovery code\*\*. Save it somewhere safe.

6\. Install to home screen (Chrome menu → "Install app")



\## Forgot PIN?



\- Lock screen → \*\*Forgot PIN?\*\*

\- \*\*Option 1\*\*: enter the recovery code shown when you set the PIN → set a new PIN

\- \*\*Option 2\*\*: delete all data and start fresh (only if you have no recovery code)

\- Recovery code can be viewed/copied/regenerated in \*\*Backup → PIN Lock\*\*



\## Updating the app after a deploy



When you change `index.html` or any other asset:

1\. Bump `CACHE` in `sw.js` (e.g. `'dukaan-v2'` → `'dukaan-v3'`)

2\. Redeploy

3\. Installed phones will pick up the new version after two reloads



If you forget to bump `CACHE`, installed devices keep serving the old cached

version.



\## Data



All data lives in `localStorage` on the device. Nothing is sent anywhere.

That means:



\- One device = one shop's data

\- Different browser or device = empty app (no sync)

\- Clearing site data = data gone (backup reminder banner protects against this)

\- Changing domain (e.g. adding a custom domain) = app looks empty until you import a backup

\- If you use two browser tabs on the same device, \*\*use one tab only\*\* — saves

&#x20; from a stale tab can overwrite newer changes from the other tab



Export a backup regularly. The amber banner on the Billing tab reminds you.



\## Known limitations



\- \*\*Single device, single user\*\* — no cloud sync, no multi-user, no staff logins

\- \*\*No customer records\*\* — phone is per-bill only, no khata

\- \*\*No barcode scanning\*\* — search by name only

\- \*\*No receipt printer\*\* — WhatsApp only

\- \*\*PIN is client-side\*\* — not real security, just keeps hands off the phone

\- \*\*No GST/tax\*\* — fine for small shops, not for registered ones

\- \*\*PIN recovery\*\* — depends on the recovery code being saved. If you lose both

&#x20; the PIN and the recovery code, only a full data wipe can unlock the app.



\## License



MIT — see `LICENSE`.

