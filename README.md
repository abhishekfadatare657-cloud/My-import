# MY IMPORT — Design 2 profile fixes

## Fixed
- Performer cards now open a dedicated profile page.
- The profile page shows linked videos and separate Images / GIFs sections.
- Each unlocked performer card has **Choose image** and **Paste image** actions.
- Choose image opens Google Images in the browser with the search phrase:
  `[performer name] xxx hot portrait pic`
- Paste image attempts to read an image copied to the clipboard and saves it as that performer's profile picture.
- If clipboard image reading is blocked by the browser, the app opens the device image picker as a fallback.
- Profile pictures are stored in the existing `mpl_catalog_v1` browser database.

## Update safely
1. Open the currently working app and use Settings → Export backup.
2. Extract this ZIP.
3. Upload the files inside the extracted folder to the root of your existing GitHub Pages repository, replacing the same-named files. Keep the repository and existing files.
4. Commit the changes and wait for GitHub Pages to deploy.
5. Close and reopen the installed app. If the old version remains, refresh the site or clear only its site cache.

## Important browser note
Google Images opens the search results; it does not automatically download an image. Open an image, copy it, return to MY IMPORT, and tap **Paste image**. Clipboard image access depends on browser support and permission; the fallback file picker is included.

This is a PWA source ZIP, not a native APK. Your catalog is stored locally in the browser. Back up first, and do not upload private videos or private backups to a public GitHub repository.
