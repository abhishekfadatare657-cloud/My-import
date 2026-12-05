# MY IMPORT — Premium Neon Update

This is a mobile-first PWA source package. It is not an APK.

## Update your GitHub Pages app
1. Open the app and go to **Settings → Export backup** before updating.
2. Download and extract this ZIP.
3. Upload the five files (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`) to the root of your existing GitHub repository, replacing files with the same names. Do not delete the repository.
4. Commit the changes and wait for GitHub Pages to publish.
5. Reopen the app in Chrome/Samsung Internet and refresh. If the old version remains, clear only the site cache/service worker for the website and reload; do not clear site storage unless you have exported a backup.

The app keeps the existing `mpl_catalog_v1` localStorage key. The update does not intentionally reset your catalog. Keep private media out of a public GitHub repository. Browser-local media remains on your device and is not uploaded by this package.
