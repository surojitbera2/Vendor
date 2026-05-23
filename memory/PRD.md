# Vendor Inventory App — Bug Fix PRD

## Original Problem Statement
GitHub repo: https://github.com/surojitbera2/Vendor
Issue 1 — "Add New Item" on Products page returned HTTP **400**.
Issue 2 — Console error: `Error fetching company data: Network response was not ok`.

## Tech Stack
- Frontend: React + Vite (`/client`)
- Backend: Node + Express + Mongoose (`/server`)
- DB: MongoDB

## Fixes Applied (Jan 2026)

### Round 1
- **`client/src/components/Admin/AdminProducts.jsx`** — added full
  client-side validation for every required field; toast now surfaces
  the actual backend error message.
- **`client/src/components/Auth/login.jsx`** — removed the bogus
  `response.ok` / `response.json()` calls on `getCompanyDetails()` (it
  already returns parsed JSON), which always threw "Network response was
  not ok".
- **`server/Controllers/productController.js::addProduct`** — explicit
  field-level validation with clear missing-field messages; fixed
  duplicate-product bug (when product with same name + branch existed,
  it now updates the existing product/stock instead of creating an
  orphan duplicate).

### Round 2 — Remove `productQuality` field entirely (per user request)
Files updated:
- `server/models/productModel.js` — removed `productQuality` field
- `server/models/stockModel.js` — removed `productQuality` field
- `server/Controllers/productController.js` — removed `productQuality`
  from destructuring, validation, product/stock create + update paths
- `server/Controllers/salesController.js` — removed `productQuality`
  from `getSaleById` populate projection
- `client/src/components/Admin/AdminProducts.jsx` — removed state,
  validation, form input, and table column for Product Quality;
  adjusted table colSpan accordingly
- `client/src/pages/Products.jsx` (user-facing) — removed state,
  request payload, and table column; adjusted colSpan
- `client/src/components/Invoice.jsx` — removed `itemQuality` from
  state, populated map, PDF table (head + columnStyles + halign
  threshold), and HTML table head/body/total rows

Net change: 8 files, +110 / -103 lines. All edited files pass ESLint.

## Deployment Note
This repo is NOT on the Emergent platform — fixes are applied in the
cloned working copy at `/app/vendor_repo`. The user must:
1. Pull the diff into their GitHub repo.
2. Redeploy backend (`server`) and rebuild/redeploy frontend (`client`)
   on `jijemsapi.dmtechnologies.co.in`.

### IMPORTANT — Existing data cleanup
Because `productQuality` was removed from the schema, existing
documents in `products` and `stocks` collections will still carry the
old `productQuality` field. Mongoose ignores unknown fields on read so
nothing breaks, but if you want to clean it up:

```js
// run once in mongosh, against the production DB
db.products.updateMany({}, { $unset: { productQuality: "" } });
db.stocks.updateMany({},   { $unset: { productQuality: "" } });
```

## Backlog / Suggested Next Items
- P1: Protect `/api/products` routes with JWT auth (currently public).
- P1: Add Mongo compound index on `(productName, branchId)` to harden
  against race-condition duplicates.
- P2: Replace `alert()` / `window.confirm` with consistent toast/modal UX.
- P2: Add CSV import for products (admin onboarding speed).
