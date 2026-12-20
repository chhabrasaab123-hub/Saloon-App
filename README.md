# सैलून टोकन — Android APK Build Project

This folder is a ready-to-compile Capacitor Android wrapper for **सैलून टोकन** (`com.salontoken.app`).

## Option A: Build APK automatically on GitHub (No Android Studio required)
1. Create a new GitHub repository and upload all files from this ZIP.
2. Open the **Actions** tab in GitHub and run **Build Android APK**.
3. When it finishes (~3 minutes), download `salon-token-debug-apk` and install `app-debug.apk` on your Android phone.

## Option B: Build locally with Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Inside Android Studio, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Mode configured
- **Offline Standalone Bundle**
- Bundled web app: `www/index.html`
