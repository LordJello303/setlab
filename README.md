# SetlistPro Android Project

This is a complete, 100% offline Android WebView project for **SetlistPro**.
- Zero external CDN dependencies (works on stage with no Wi-Fi or cell signal)
- `FLAG_KEEP_SCREEN_ON` enabled so your phone/tablet stays awake during gigs
- `localStorage` enabled so your setlists and song library persist across launches

## Option 1: Build a Downloadable APK for Free via GitHub Actions (No Android Studio)
1. Create a new GitHub repository and upload all files from this folder (including `.github/workflows/build-apk.yml`).
2. Open the **Actions** tab in your GitHub repo and wait ~2 minutes for **Build SetlistPro APK** to finish.
3. Click the completed run and download **SetlistPro-debug-apk** from the Artifacts section, unzip it, and install `app-debug.apk` on your Android device.

## Option 2: Build On-Device with AndroidIDE or Locally with Android Studio
Open this folder in AndroidIDE (on Android) or Android Studio and run **Build > Build APK(s)**.
