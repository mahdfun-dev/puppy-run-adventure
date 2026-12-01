# Puppy Run Adventure

A simple 3D browser runner prototype packaged with Capacitor for a cloud Android debug build.

## GitHub Pages hosting
For the browser version, copy `www/index.html` to the repository root as `index.html` as well as keeping `www/index.html` in place for the Android build. In GitHub: Settings -> Pages -> Deploy from a branch -> `main` -> `/(root)` -> Save.

## Android APK build
Upload the complete project to the root of your GitHub repository, including the hidden `.github/workflows/build-apk.yml` file. Open the Actions tab and run **Build Puppy Run Adventure APK**. Download the `puppy-run-adventure-debug-apk` artifact and extract `app-debug.apk`.

This is a test/debug APK, not a Play Store signed release. The game loads Three.js from a CDN, so internet access is required.
