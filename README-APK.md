# AI ভিডিও মেকার — Android APK Build Guide

Package ID: com.aivideomaker.studio
Hosted App URL: https://ais-dev-t2m4l3y5gyxg3q4of4kxux-120323332473.asia-northeast1.run.app

## Option 1: Fastest Zero-Setup APK (PWABuilder)
1. Open https://www.pwabuilder.com
2. Paste your live app URL: https://ais-dev-t2m4l3y5gyxg3q4of4kxux-120323332473.asia-northeast1.run.app
3. Click **Start** -> **Package for Stores** -> **Android** -> **Download Package**.
4. Extract and install the generated `.apk` on your Android phone.

## Option 2: GitHub Actions Cloud APK Build
1. Upload the contents of this ZIP to a new GitHub repository.
2. Open the **Actions** tab -> Run **Build Android APK**.
3. Download `app-release-apk` from the completed workflow artifacts.

## Option 3: Local Android Studio / Bubblewrap CLI
1. Install Node.js 20+ and Java 17.
2. Run:
   ```bash
   npm run twa:build
   ```
   Or with Capacitor:
   ```bash
   npm run cap:setup
   npm run cap:open
   ```
