<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/eedda0df-a8b7-44b8-b33a-f0fa29c51081

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Run the app:
   `npm run dev`

## Install As Mobile App (PWA)

1. Build and deploy on HTTPS (or test locally on `localhost`):
   `npm run build`
2. Open the site in mobile browser.
3. Use browser menu:
   - Android Chrome: **Add to Home screen**
   - iPhone Safari: **Share > Add to Home Screen**

## Build Android APK (Capacitor)

1. Install required tools:
   - Node.js (already used for this project)
   - Java JDK 17+
   - Android Studio (SDK + Platform Tools)
2. Set environment variables:
   - `JAVA_HOME` -> your JDK path
   - Add `%JAVA_HOME%\bin` to `PATH`
3. Sync web app into Android project:
   `npm run android:sync`
4. Build debug APK:
   `npm run apk:debug`
5. Output APK path:
   `android/app/build/outputs/apk/debug/app-debug.apk`

For release APK/AAB, open Android Studio:
`npm run android:open`
