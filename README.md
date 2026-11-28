# Spain Travel Journal v2

Editorial × Minimal, mobile-first, offline-ready travel organiser.

## Files
- `index.html`: complete application
- `manifest.json`: install-to-home-screen metadata
- `service-worker.js`: caches the app shell for offline opening

## Features
- Overview, daily itinerary, transport, accommodation, places, expenses, documents, checklist, settings
- Structured add/edit/delete forms
- Related place, booking and document selectors
- Local IndexedDB storage
- Attachments for documents (PDF/images, max 12 MB each)
- Expense categories, currency preservation and payer/split fields
- Checklist with completion tracking
- Encrypted manual export/restore using PBKDF2 + AES-GCM
- No external APIs, analytics, paid database, third-party login or billing

## Important privacy and cost boundaries
- No credit card or auto-billing is required by this app.
- GitHub Pages hosts the public app code. It is not a private login website.
- Personal records and attachments remain in the browser's local IndexedDB on each device; there is no automatic sync.
- Local browser storage is not encrypted at rest. Device lock is important, especially if storing accommodation access codes.
- Browser data may be cleared. Export encrypted backups regularly and keep the password separate.
- Backups are versioned; v1 backups are not compatible with v2.
- Map links are stored as text and only opened when clicked. No Maps API is called.
- The app does not automatically fetch exchange rates. EUR/GBP/USD amounts are preserved separately; no combined converted total is implied.

## Deploy
Replace the existing repository's `index.html`, `manifest.json`, and `service-worker.js` with these files at the repository root. Commit changes. GitHub Pages will redeploy automatically. On mobile, open the site online once, wait for the update, close/reopen it, then test offline.
