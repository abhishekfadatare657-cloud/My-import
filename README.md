# MY IMPORT — Design 2 Android-first redesign

This package updates the existing offline-first PWA appearance to the selected Design 2 direction: black surfaces, neon pink/purple accents, rounded cards, compact mobile header, quick access tiles, and a five-item bottom navigation.

## Data preservation
- The existing localStorage key `mpl_catalog_v1` is unchanged.
- Existing catalog records, performer names/photos, videos, favorites, studios, bookmarks, game progress and JSON backup behavior are retained by the existing application logic.
- The redesign changes presentation and navigation; it does not intentionally clear or migrate user data.

## Install/update on GitHub Pages
1. In the currently working app, export a JSON backup first (Settings → Export backup).
2. Keep your existing GitHub repository. Do not delete it.
3. Extract this ZIP. Upload the extracted files (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `README.md`) to the root of your existing repository, replacing the same-named files.
4. Commit the changes and wait for GitHub Pages to deploy.
5. On Android, close the installed shortcut, reopen it, and refresh. If the old cached design remains, clear only the site cache for the GitHub Pages site, then reopen.

## Important
- This is a Progressive Web App (PWA) package for Android browser installation, not a native APK.
- The app stores catalog information in browser storage. Export a backup before updating or clearing browser/site data.
- Private media files should remain on your device and should not be committed to a public GitHub repository.
