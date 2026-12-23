TINDATRACK v2 — LOCAL TESTING BUILD

REQUIREMENTS
- Node.js 18 or newer
- A modern browser

RUN THE APP
1. Extract the TindaTrack folder.
2. Open a terminal inside the TindaTrack folder.
3. Run: npm start
4. Open: http://localhost:3000
5. Register a store-owner account or sign in with the administrator account below.

ADMINISTRATOR LOGIN
Email: admin@tindatrack.test
Password: admin123!

OWNER LOGIN
Register your own store account on the Register page.

FEATURES INCLUDED
- Server-side registration/login using Node.js built-in HTTP server and scrypt password hashes.
- Bearer-token session for local testing.
- JSON-file persistence in data.json (created automatically).
- Product catalog with product photos, categories, search and category filter.
- Add to cart, Buy Now, checkout and stock deduction.
- Walk-in sale recording, expenses, low-stock display and inventory.
- Restocking records supplier purchase cost as an expense and increases stock.
- Admin-only catalog add/remove controls and registered-account overview.

TEST
Run: npm test

IMPORTANT LIMITATIONS
This is a local prototype for school demonstration/testing, not a production-ready online store. Data is stored in data.json, tokens are stored in the browser, and product photos use remote image URLs. Change the administrator password and use a proper database, HTTPS, secure cookies, rate limiting, validation, backups and stronger role/store isolation before deployment. Each owner has a separate seeded product inventory. The administrator account has its own catalog and a global account overview; it does not yet manage another owner's individual inventory remotely.

ANDROID / CAPACITOR
The included Android project is retained. The Node server must be hosted separately for an Android build to use the backend; this local web server is for browser testing on the same computer.
