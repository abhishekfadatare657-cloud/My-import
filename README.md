# MY IMPORT — Six Upgrade Pack

This package upgrades the current MY IMPORT web app while retaining its existing dark premium pink/purple appearance, page structure, five-tab navigation, and catalog storage key (`mpl_catalog_v1`).

## Included upgrades
1. Improved global search across videos, performers, studios, tags, images and GIFs, with suggestions and recent searches.
2. Performer profile media tools: add images/GIFs to the open profile, edit/replace profile photo using the existing picker/paste fallback, and remove a profile photo.
3. Full-screen image/GIF viewer with swipe/arrow navigation, zoom, favorite toggle, performer reassignment, and bulk selection/deletion.
4. Video filters, sorting, grid/list layout, recently watched tracking, and duplicate-title warnings.
5. Automatic best-effort recovery snapshot before catalog writes, manual export, restore previous snapshot, and merge-backup option.
6. Storage-use indicator, lazy-loaded media thumbnails, refreshed offline cache, and safer restore behavior.

## IMPORTANT — protect your current data first
Before replacing app files on GitHub, open the currently installed MY IMPORT app on the same browser/device where your data is stored. Go to **More → Backup & privacy → Export backup** and save the JSON file somewhere safe. The ZIP contains app code only; it does not contain your browser's private catalog or media.

The upgrade keeps the same `mpl_catalog_v1` key and the existing data fields. It does not intentionally clear localStorage. Still, export a backup first because browser storage can be cleared independently of GitHub files.

## Install on GitHub Pages
1. Download and extract this ZIP.
2. Open the existing `My-import` GitHub repository.
3. Upload the extracted files (`index.html`, `sw.js`, `manifest.json`, `icon.svg`, and `README.md`) to the repository root, replacing matching app files.
4. Commit the changes and wait for GitHub Pages to publish.
5. Reopen the live app in the same browser profile. If an old screen remains, close the app fully and reopen it after the service worker refreshes.
6. If the catalog appears empty, do not add new data or clear browser storage. First confirm you are using the same browser profile and that the app's local data was not cleared. Use your exported JSON backup only if needed.

## Important limits
- Automatic snapshots are best-effort and depend on available browser storage. Continue exporting JSON backups regularly.
- The backup contains catalog metadata and embedded images/photos/GIFs and any video data stored inside the app. Very large local videos may exceed browser storage limits.
- Google Images search opens a browser search page; it does not silently download or import images.
- Offline support works after the app has been loaded successfully at least once while online.
