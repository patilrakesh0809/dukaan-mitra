# 🧁 Dukaan Mitra

A simple, offline-first inventory and sales manager built for small bakeries and cafes. Runs entirely in the browser — no backend, no accounts, no data leaves the device.

---

## About

Dukaan Mitra is a single-page web app that helps a small shopkeeper track ingredients, menu items, recipes, sales, wastage and daily closing — all from a phone or tablet. It is designed to be fast to use during a rush, works without internet, and stays out of the way.

The app is built as a **Progressive Web App** so it can be installed on a home screen and used offline.

---

## Features

### Billing
- One-screen point of sale with product search and category filters
- Cash / UPI / Card payment selection
- Discounts and optional customer phone number
- Auto-generated bill numbers (`YYYYMMDD-NNN`)
- WhatsApp bill sharing with one tap
- Stock warning before completing a sale

### Menu & recipes
- Add menu items with price and category
- Map each item to its ingredients (recipe) — e.g. 1 Veg Sandwich = 2 bread slices + 1 cheese slice + 5g butter + 1 packaging
- Selling an item automatically deducts ingredients from stock
- Items without a recipe are flagged

### Ingredient stock
- Track ingredients with unit, cost, and low-stock level
- Batch-based stock with expiry dates
- FEFO (first-expiry-first-out) deduction when selling
- Expiring-soon alerts on the dashboard
- Purchase entry with supplier, cost, expiry and date
- Recent purchases list

### Wastage
- Record expired, damaged, leftover or failed-batch items
- Cost of wastage tracked automatically
- Delete a wastage entry to restore the stock

### Daily closing
- Sales totals by payment method (Cash / UPI / Card)
- COGS, wastage cost, estimated profit
- Cash reconciliation — enter counted drawer cash, see the difference
- Bill history with resend / edit / void actions
- Date range filters: today, yesterday, last 7 days, last 30 days

### Best Sellers
- Ranked list of items by quantity, revenue, or profit
- Period filters: today, last 7 days, last 30 days, all time
- Summary cards — total items sold, unique items, revenue, profit
- Relative bars for each item

### Bill management
- Void a bill — restores ingredients and excludes it from reports
- Edit a bill — voids the original and creates a corrected one
- Resend any bill on WhatsApp

### Security
- Optional 4-digit PIN lock
- Recovery code generated when a PIN is set
- "Forgot PIN?" flow — unlock with recovery code, or reset all data
- Recovery code can be viewed, copied or regenerated

### Backup & data
- Export full backup as JSON
- Export sales as CSV
- Restore from a backup file
- Backup reminder banner if never backed up or if the last backup is 3+ days old

### Offline & install
- Works offline once loaded (service worker caches the app shell)
- Installable on home screen (Chrome / Edge / Android; Safari via "Add to Home Screen")

---

## Tech stack

- **HTML, CSS, JavaScript** — no frameworks, no build step
- **localStorage** — all data stored on the device
- **Service Worker** — offline caching
- **Web App Manifest** — installable PWA
- **WhatsApp click-to-chat** (`wa.me`) — bill sharing

---

## Project structure
dukaan-mitra/
├── index.html # The entire app — HTML, CSS and JS
├── manifest.json # PWA metadata
├── sw.js # Service worker for offline caching
├── icon.svg # App icon
├── netlify.toml # Static-site config
├── README.md # This file
├── LICENSE # MIT license
└── .gitignore

---

## Running locally

Open `index.html` in any modern browser. That's it — no server or build required.

To test the offline/PWA behaviour, serve the folder over `http://localhost` (any static file server works) and open it in Chrome or Edge.

---

## Data & privacy

- All data is stored in **`localStorage`** on the device where the app is opened.
- **Nothing is sent to any server.** No analytics, no tracking, no accounts.
- Data is **per device and per browser** — opening the app on another device shows an empty app, and there is no sync between devices.
- Clearing browser site data, resetting the device, or changing the domain **will make the app look empty** — the only protection is exporting a backup regularly.
- The backup reminder banner on the Billing tab is there to help with this.
- Use **one tab at a time** on a device; two tabs open at once can overwrite each other's changes.

---

## Known limitations

- **Single device, single user** — no cloud sync, no multi-user support, no staff logins
- **No customer records** — phone number is per-bill only, no khata / credit tracking
- **No barcode scanning** — items are selected from a grid or searched by name
- **No receipt printer** — bills are shared via WhatsApp only
- **PIN lock is client-side** — it keeps casual hands off the phone, but is not real security
- **No GST / tax** — suitable for small shops, not for tax-registered businesses
- **PIN recovery depends on the recovery code** — if both PIN and recovery code are lost, only a full data wipe can unlock the app
- **Storage is limited** by `localStorage` (~5 MB per origin) — enough for years of one shop's data, but export backups periodically

---

## License

MIT — see [LICENSE](LICENSE).
