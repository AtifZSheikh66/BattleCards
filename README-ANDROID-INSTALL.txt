INJUSTICE CARD CLASH — ANDROID PWA INSTALLATION GUIDE
=====================================================

IMPORTANT: Android Chrome requires a PWA to be served over HTTPS (or localhost)
for the "Install App" prompt and offline Service Worker to work. Opening index.html
directly from file:// will run the game, but won't trigger PWA installation.

FASTEST WAY TO INSTALL ON ANDROID (FREE, 1 MINUTE):
1. Unzip this folder on your phone or PC.
2. Go to https://app.netlify.com/drop (or upload the folder to GitHub Pages / Vercel).
3. Drag and drop the unzipped folder (containing index.html, manifest.json, sw.js, and icons/).
4. Open the generated https://... link in Chrome on your Android phone.
5. Tap the Chrome menu (3 dots) -> "Install app" (or open Settings inside the game
   and tap "INSTALL ANDROID APP").
6. The app icon will appear on your Android home screen and launch full-screen
   and 100% offline!
