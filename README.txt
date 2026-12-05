# My-import — upgraded personal library PWA

## What's new
- Keeps your existing catalog, favorites, studios, bookmarks, makeover game and JSON backup.
- Adds 50 free performer profile entries and 50 locked entries.
- Every 5 correct quiz answers unlocks one more locked profile (up to 50).
- Quiz moves to the next question after an answer and finishes the round automatically.
- Score, correct-answer count, unlocked profiles and added profile photos are saved in this browser.
- Profile cards include a Find face photo shortcut for each free and locked performer; it opens a name-specific image search so you can choose and upload the correct non-explicit portrait. Automatic matching is not guaranteed, so check the face before saving. No nude images are included.

## Update your GitHub Pages app
1. Export a JSON backup from your current app first.
2. Keep your existing GitHub repository; do not delete it.
3. Extract this ZIP on your phone.
4. Open your GitHub repository in Chrome → **Add file → Upload files**.
5. Upload the files inside the `My-import-main` folder (not the outer folder), replacing same-named files.
6. Scroll down and tap **Commit changes**.
7. Wait for GitHub Pages deployment, then refresh the app and close/reopen it.

Never upload your backup, private videos or private photos to a public GitHub repository. This is a PWA, not an APK.

## Performer profile update
- Tap any performer card (including locked profiles) to open its detail page.
- Add/change/remove a face photo; the same saved portrait is used in the Guess the Performer quiz.
- Attach existing Videos-library entries, and add separate GIF and image attachments.
- Delete one profile or select multiple profiles and delete them together.
- Profile images and attachments are saved locally in this browser and included in JSON backups.
- Video attachments link to existing Videos entries; they do not duplicate large video files.
- For accurate face portraits, use Find face photo online and save a suitable non-explicit image, then upload it. Automatic image matching is not guaranteed.
- Keep photos under 2 MB and GIFs/images under 1.5 MB to reduce storage problems.

- New adult-themed, non-graphic Truth or Dare and Would You Rather games.
- Bulk selection supports the current tab or all remaining free and locked profiles, with clear selection and delete selected controls. Bulk deletion also removes selected profiles’ saved photos and attachments.
- Existing localStorage key mpl_catalog_v1 is preserved; the service worker cache is bumped to v4.


V3 Google Images shortcut
-------------------------
Open a performer profile and tap "Search Google Images". The app navigates to Google Images in the same window with that performer's name plus "xxx hot pic" (use the browser Back button to return). To add a result, copy the image if the browser offers Copy image, return to the app, open the performer profile, tap the Paste area, then long-press and choose Paste. If Android does not provide image paste, use the file picker. Android/browser security does not allow a website to directly take an image from a separate Google tab and save it into the app without the user's download/upload action. Use only images you have the right to use.


V7 home-screen compatibility update:
- Google Images navigation stays in the same window (no popup window).
- Paste pic attempts clipboard image read only from the direct button tap, then offers manual long-press Paste fallback.
- Paste events can accept image data, image HTML, or a copied image URL.
- Service worker uses network-first navigation and forces update checks to avoid stale home-screen app code.
- Existing localStorage catalog key mpl_catalog_v1 is unchanged.


V8 update: larger performer cards with full-image fit, a dedicated full-screen performer detail view, and per-performer Google GIF search plus Paste GIF support. Existing localStorage key mpl_catalog_v1 is unchanged.


## Scenes category image management update
- Scenes now includes a category grid and separate category detail view.
- Add, rename and manage categories; each category stores its own cover and image gallery.
- Tapping a category cover opens Google Images in the same tab with the category name plus `XXX hot`. Use the browser Back button to return.
- Category detail controls include Add Image, Paste Image, Change Cover, Set as Cover and Delete Image.
- Paste attempts clipboard image reading when the browser permits it, and includes a focused long-press Paste area as a fallback.
- Category information is saved inside the existing `mpl_catalog_v1` catalog object, so the existing JSON backup/restore flow includes it.
- Image files are limited to 900 KB each in this build to reduce local-storage quota failures.

### Android clipboard limitation
Samsung Internet and Android may copy an image URL or webpage text instead of the actual image bytes from Google Images. The app will store an available image link when one is pasted, but a remote link may later stop working. For the most reliable permanent copy, use **Add Image** to select an image file saved on the device. Clipboard access is subject to browser permissions and standalone/PWA support; no app can force Google Images to place image bytes on the clipboard.

### Important
- Export a JSON backup from the app before replacing the deployed files.
- This ZIP is a project package, not a deployment. Upload the contents of `My-import-main` to the root of your existing GitHub repository and commit the changes.
- Do not upload private catalog backups or personal media to the public repository.


FILE MANAGER UPGRADE v1
- Original video files stay in phone storage; MY IMPORT stores metadata and compressed thumbnails only.
- On browsers supporting the File System Access API, selected file handles are saved in IndexedDB and access can be re-authorized.
- Other browsers use a multi-select fallback; those files may need to be selected again after the page is closed.
- Android system share sheet is used to pass a selected video to compatible apps when supported. A PWA cannot guarantee a dedicated Android ACTION_VIEW player chooser; that requires a native Android companion.
- Removing a catalog entry never deletes the original phone file.


Playback update: tapping Play opens the selected video in a new Chrome tab with Chrome video controls. The app does not call the Android share sheet or app chooser.
