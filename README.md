# Optical Pricing App - Ready to Build APK

This package contains a simple React web app and a Capacitor config so you can build an Android APK.

## Steps to build APK (on your machine)

1. Install Node.js (>=16) and npm.
2. Open a terminal in this project folder.
3. Run:
   ```
   npm install
   npm run build
   npx cap init
   npx cap add android
   npx cap copy
   npx cap open android
   ```
4. Android Studio will open. In Android Studio:
   - Let it sync/gradle build.
   - Connect an Android device or use an emulator.
   - Build > Build Bundle(s) / APK(s) > Build APK(s).
   - Locate the APK in `android/app/build/outputs/apk/`.

## Notes
- You may need to install Android SDK & Java SDK. Android Studio will prompt you.
- Replace `appId` in `capacitor.config.json` with your package identifier if desired.
- You can customize the app icon and splash screen in the Android project inside `android/` after `npx cap add android`.
