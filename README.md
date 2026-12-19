# Expense Tracker — free static build

This is a static, browser-only version of Expense Tracker for free static hosting such as GitHub Pages. It includes the app UI, but **does not include the imported bank-statement rows** or a server API. Your entries are stored in `localStorage` in the browser that opened the site.

## Publish without Git installed

1. Create a **public** GitHub repository (GitHub Pages is included for public repositories on GitHub Free).
2. Extract the project ZIP on your computer.
3. In the repository, choose **Add file → Upload files**, upload the files from this folder, and commit them to `main`.
4. Open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save. The site URL appears in the Pages section after publishing.

The source contains no transaction rows. Keep your downloaded backup JSON private and never upload it to the public repository.

## Move your current transactions

In the current Expense Tracker preview, wait until it says **Saved to server ✓**, then use **Backup (JSON)**. Open the published static app and choose **Restore backup**. The restored transactions stay in that browser's local storage and are relabeled locally so statement rows can still be removed as a group.

## Important limits

- No monthly hosting charge is required for the static option, but it is **not server sync**. Data stays in the same browser profile and site origin; it will not follow you to another device/browser and may be lost if site data is cleared. Download backups regularly.
- GitHub Pages sites from public repositories are publicly viewable. The app source is sanitized, but the app has no account login and provides no cloud storage.
- The current Arena preview is still available separately; this package is the no-cost static alternative.
