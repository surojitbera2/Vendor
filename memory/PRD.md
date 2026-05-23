# Vendor Inventory App — Bug Fix PRD

## Original Problem Statement
GitHub repo: https://github.com/surojitbera2/Vendor
When admin tries to **Add New Item** on the Products page, the request to
`POST /api/products` fails with HTTP **400** and the UI shows a generic
"Failed to add product" toast. Console also shows
`Error fetching company data: Error: Network response was not ok`.

## Tech Stack
- Frontend: React + Vite (`/client`)
- Backend: Node + Express + Mongoose (`/server`)
- DB: MongoDB

## Root Cause Analysis
1. **400 on Add Product** – `AdminProducts.jsx::handleAdd` only validated 3
   fields (`branchId`, `vendorId`, `unit`). The Mongoose `Product` model
   requires 8 fields. Any blank required field (commonly `productQuality`,
   `productName`, `quantity`, prices) triggers a Mongoose `ValidationError`
   which the controller catches and returns as `400`. The frontend toast
   discarded the backend error message, so the user could not see *which*
   field was the problem.
2. **"Error fetching company data: Network response was not ok"** –
   `login.jsx::fetchCompanyData` called `getCompanyDetails()` (an axios
   helper that already returns parsed JSON) but treated the result as a
   raw `fetch` Response (`response.ok`, `response.json()`). It always
   threw the "Network response was not ok" error.
3. **Orphan products on duplicate name** – Backend `addProduct` always
   created a brand-new Product document even when one with the same
   `productName` + `branchId` already existed; stock was then attached to
   the *old* product, leaving the new product with no stock record.

## Fixes Applied (Jan 2026)
- `client/src/components/Admin/AdminProducts.jsx`
  - Added complete client-side validation for all required fields
    (productName, vendor, branchId, quantity, purchasePrice, sellingPrice,
    productQuality, unit).
  - Toast now surfaces the actual backend error message
    (`error.response.data.error` / `message`) so the user knows what's
    wrong.
  - Trim string inputs before sending.
- `client/src/components/Auth/login.jsx`
  - Removed the bogus `response.ok` / `response.json()` calls; just uses
    the parsed data returned by `getCompanyDetails()`.
- `server/Controllers/productController.js::addProduct`
  - Explicit field-level validation with a clear missing-field message.
  - When a product with the same name in the same branch already exists,
    update that product + its stock instead of creating an orphan
    duplicate.
  - Added `console.error` for backend diagnostics.

## Deployment Note
This repo is NOT on the Emergent platform — fixes are applied in the
cloned working copy at `/app/vendor_repo`. The user must:
1. Pull the diff (or copy the three changed files) into their GitHub repo.
2. Redeploy backend (`server`) and rebuild/redeploy frontend (`client`)
   on `jijemsapi.dmtechnologies.co.in`.

## Backlog / Suggested Next Items
- P1: Add server-side input trimming + index on `(productName, branchId)`
  in `Product` collection to prevent race-condition duplicates.
- P1: Add JWT auth middleware to `productRoutes` (currently unprotected).
- P2: Replace `alert()`/window.confirm with consistent toast/modal UX.
- P2: Add unit/e2e tests around the Add Product flow.
