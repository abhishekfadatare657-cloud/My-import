# MY IMPORT — Design 2 privacy, customization & player update

This update adds: PIN screen lock with inactivity/background auto-lock, private viewing mode that blurs media previews, saved appearance controls (accent colour, card size, grid columns, animation intensity and Home sections), and a remembered playback route (built-in player or Android share/open-with chooser).

## Important Android player limitation
A GitHub Pages PWA cannot inspect Android's installed-app list or force a specific third-party player as the permanent default. In Android chooser mode, MY IMPORT sends the selected video through the system share sheet when supported. Select the player you want in Android; if Android displays an **Always** option, choose it there. Otherwise Android may ask again. The app remembers your chosen routing mode, not the installed app package.

## Privacy limitation
The PIN lock is an app-level screen lock, not encryption. It helps prevent casual access but does not encrypt catalog records or video data stored by the browser. Biometric unlock is not reliably available to a static GitHub Pages PWA.

## Safe update
1. Open the current app and export a JSON backup first.
2. Extract this ZIP.
3. Upload the extracted files to the root of your existing GitHub repository, replacing matching files. Do not delete the repository.
4. Commit changes and wait for GitHub Pages deployment.
5. Close/reopen the installed shortcut and refresh.

The existing `mpl_catalog_v1` catalog key and existing app data structure are retained. The new preferences and PIN hash use separate keys. Private videos/photos and backup files must not be uploaded to a public repository. This is a PWA update, not an APK.


Playback update: tapping Play opens the selected video in a new Chrome tab with Chrome video controls. The app does not call the Android share sheet or app chooser.
