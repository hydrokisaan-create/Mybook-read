MYBOOK READER - Android installable web app

WHAT IT DOES
- Import PDF and EPUB books
- Store books in this browser on this device (IndexedDB)
- Remember last-read PDF page / EPUB reading position approximation
- Save bookmarks and selected-text highlights/notes
- Dark mode
- Read visible page/chapter aloud using your Android/browser text-to-speech engine
- Search PDF text page-by-page; EPUB search checks the currently displayed section
- Export and restore a full JSON backup (includes book files)

IMPORTANT LIMITATIONS
- This is a Progressive Web App (PWA), not a signed native APK.
- PDF.js and EPUB.js are loaded from public CDNs. Internet is required the first time and for library updates; offline availability of these libraries depends on browser caching.
- The books themselves are stored locally in the browser. Backup/Restore lets you move a library manually, including by saving the backup to Google Drive. This is not automatic cloud sync or a multi-device account.
- PDF text-to-speech reads the current page. EPUB text-to-speech reads the currently visible section.
- EPUB search is limited to the currently visible section in this starter version.

HOW TO USE
1. Host this folder on an HTTPS static host (for example, a free static hosting service).
2. Open the hosted URL in Chrome on Android.
3. Chrome menu > Install app / Add to Home screen.
4. Open MyBook Reader and upload PDF or EPUB books.
5. Use Backup to export a copy; store it safely (for example, in Google Drive). Use Restore on another device to import it.

For local testing, open index.html from a local web server. Some PWA install/offline features require HTTPS or localhost.
