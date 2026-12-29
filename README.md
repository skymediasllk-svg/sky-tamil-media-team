# SKY TAMIL MEDIA TEAM — Android WebView project

Website: https://team.skytamilnews.com/

## Included
- Android WebView wrapper
- JavaScript and DOM storage for the portal
- Android file chooser bridge for website uploads
- DownloadManager integration for PDF and other downloads
- Back navigation and state restoration
- Android 13+ notification permission request
- Dark navy app window styling

## Important limitations
This is the Android project source, not a compiled/installable APK. This workspace does not have the Android SDK/Gradle build toolchain, so a signed APK cannot be produced here.
Push notifications are **not connected yet**: the website must provide a push service (normally Firebase Cloud Messaging), and the Firebase project configuration and server-side token registration must be supplied before notifications can work. The Android notification permission alone does not create push delivery.

## Build an APK
1. Install Android Studio on a computer and open this project folder.
2. Let Android Studio sync Gradle and install Android SDK Platform 35 if prompted.
3. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. The debug APK will be in `app/build/outputs/apk/debug/app-debug.apk`.
5. For distribution, use **Build → Generate Signed Bundle / APK** and create a release signing key.

Package name: `com.skytamilmedia.team`
App label: `SKY TAMIL MEDIA TEAM`

## Website requirements
For upload and download to work, the portal must expose standard HTML file inputs and download links. If the site uses a custom JavaScript upload flow or authentication popups, test those flows on a device and adjust the WebView as needed.
