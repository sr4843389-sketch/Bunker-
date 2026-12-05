# CSE-AIML Attendance Tracker (PWA)

## Deploy with GitHub Pages
1. Extract this ZIP file.
2. Create a new GitHub repository (or open the repository you want to use).
3. Upload **all files and folders inside this package** to the repository's root. Make sure `index.html` is in the root, not inside another folder.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for GitHub Pages to publish the site. Open the Pages URL using HTTPS.

## Install it on Android
1. Open the published GitHub Pages URL in Chrome.
2. Open Chrome's menu (⋮) and choose **Install app** or **Add to Home screen** if available.

## Notes
- The service worker caches the app shell so it can reopen offline after the first successful load. Third-party resources such as Tailwind, Google Fonts, and Lucide are loaded from their CDNs and may need internet access.
- Attendance data is stored by the app in the browser on the device. Browser storage is not automatically shared between devices; use the app's export/backup option if available before clearing browser data.
- GitHub Pages provides HTTPS, which is required for service workers and PWA installation.
