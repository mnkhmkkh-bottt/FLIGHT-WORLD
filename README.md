# FLIGHT WORLD v0.3.6 — Offline Android project

Mobile-first Three.js flight game. Aircraft models and audio are stored locally under `public/`; runtime model loading uses relative local asset paths and does not require an internet connection.

## Android wrapper

The `android/` project uses a standard Android `Activity` with an embedded WebView (no Capacitor dependency). `MainActivity.java` loads `file:///android_asset/index.html`.

To prepare the WebView assets, install the Node dependencies and run `npm run build`, then copy the CONTENTS of `dist/` into `android/app/src/main/assets/`. The Android app has no INTERNET permission.

See `android/README-TR.md` for the exact steps. This source ZIP does not contain a compiled APK.
