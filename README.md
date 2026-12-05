# LIVE SELLER PRO — Android starter project

This is a first offline-capable Android starter app for managing TikTok LIVE sales.
Package name: `com.livesellerpro.app`

## Included in this starter
- Add buyer, product/code, quantity and unit price
- Store orders in the running app session
- View an order list and sales total in Philippine pesos
- Paste a LIVE comment such as `@buyer MINE A12` and parse it into a draft order

## Important TikTok LIVE limitation
TikTok's public developer documentation does not currently document a general-purpose real-time LIVE chat API. The official developer registration and review process is documented at:
https://developers.tiktok.com/docs/en/getting-started-create-an-app

The TikTok Research API's video-comment endpoint is not a real-time LIVE chat feed:
https://developers.tiktok.com/docs/en/research-api-specs-query-video-comments

This starter therefore does **not** claim to capture TikTok LIVE comments automatically. It does not scrape TikTok, bypass access controls, or request your TikTok password. A future automatic connector would need an officially approved TikTok capability or a separately reviewed compliant integration.

## Build the APK
1. Install Android Studio on a computer.
2. Open this folder (`LIVE_SELLER_PRO`) as an existing project.
3. Allow Android Studio to sync Gradle and install Android SDK 35 if prompted.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location, usually `app/build/outputs/apk/debug/app-debug.apk`.

## Current prototype limitations
- Orders are held in memory and are cleared when the app process is killed.
- No login, cloud sync, product catalog, receipt printing, or real TikTok connection yet.
- This is source code, not a compiled APK. A local Android SDK/Gradle build is required to produce the installable APK.
