Pharma Office PWA v2 — build preview
====================================

Important data-preservation notes
- The IndexedDB database name remains `pharma-office-v2`, and the existing `app` object store is preserved.
- The database schema is upgraded from version 1 to version 2 by adding a separate `backups` object store. Existing app data is not intentionally deleted.
- Before replacing any live version, open the current app and export a JSON backup, then verify that the file exists in Files/iCloud Drive.
- Keep the original ZIP unchanged until the new version has been tested.

Implemented in this draft
- Customer account statement with date range, opening balance, invoices, payments, returns, running balance, print/save-as-PDF and shareable summary.
- Invoice print layout using saved office name/contact details and paper/orientation settings.
- Invoice share summary using the iOS/browser share sheet when supported.
- Full-invoice returns with stock quantity restoration and customer balance credit. This first draft does not support partial returns.
- Daily local backup snapshot refreshed while the app is used that day; manual JSON export and import remain available.
- A local pre-restore snapshot is created before importing a backup.

Known limitations
- A web app cannot reliably write directly to iCloud Drive in the background or create a backup while completely closed. Export the JSON backup to Files/iCloud Drive regularly.
- “Print / PDF” opens the system/browser print dialog; choose Save as PDF where available. The share action shares a text summary, not a PDF attachment.
- The invoice graphic barcode in this draft is illustrative and is not guaranteed to be a standards-compliant scanner-readable barcode. Replace with a validated Code 128/QR implementation before operational use.
- Test the new code on a copy and validate financial balances, returns, printing, and backup restoration before production use.
- IndexedDB data is origin-specific. If the new app runs under a different origin/domain from the old one, export the old data and import it into the new app; preserving the database name alone cannot transfer data between origins.
- Claude Artifacts is not the same as static PWA hosting. This ZIP contains multiple PWA files; depending on how the current artifact was created, replacing it may require moving the updated logic into the artifact or deploying the bundle to a static host. Do not delete the old app until the export/import and tests pass.
