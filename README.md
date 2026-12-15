# Carspot – APK-ready project

## Build in the cloud (no setup)
1. Push this folder to a free GitHub repo.
2. Actions tab > "Build APK" > Run workflow.
3. Download `carspot-debug-apk` from the finished run, unzip, install `app-debug.apk` on your phone.

## Build locally
Needs Node 18+, JDK 17, Android Studio SDK.
    npm install && npx cap add android
    (add <uses-permission android:name="android.permission.CAMERA" /> to android/app/src/main/AndroidManifest.xml)
    npm run apk

## Using it
Open the app, paste your Anthropic API key once, then tap Use camera.
The key is stored only on the phone. Don't share the installed app with others, since requests bill to your key.
