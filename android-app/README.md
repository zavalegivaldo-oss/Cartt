# CART-MZ Android app

This is a Capacitor Android wrapper for the existing website at
https://cart-mz.vercel.app/. It loads that HTTPS address directly in the
standalone Android WebView; it does not bundle, copy, or replace the website.
The tiny `www/index.html` is only a local fallback redirect used by Capacitor
packaging. Same-site navigation stays in the app, and Android's system Back
button uses the WebView history before exiting the app.

The website already has a web manifest, service-worker registration, and
standalone-display checks. They are left unchanged. This Android APK is
separate from PWA installation.

## Build a debug APK locally

Requirements: Node.js 22, Java 21, Android SDK Platform 36, and Android SDK
Build-Tools 36.0.0. Set `ANDROID_HOME` or `ANDROID_SDK_ROOT` to the SDK path.
Install the SDK packages with
`sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0"`.

```sh
cd android-app
npm ci
npx cap sync android
cd android
./gradlew assembleDebug
```

The APK is at
`android/app/build/outputs/apk/debug/app-debug.apk`. Debug builds are signed
with Android's automatically generated debug key and are intended for testing.

## Build from GitHub Actions

Open the repository's **Actions** tab, choose **Build CART-MZ Android APK**,
and select **Run workflow**. The workflow also runs on pushes that change
`android-app/**` or the workflow itself. On success, download
**CART-MZ-ANDROID-APK** from the run's **Artifacts** section. GitHub requires
sign-in to download workflow artifacts.

## Install on an Android phone

Download and open `app-debug.apk` on the phone. If Android asks, allow installs
from that download source, then confirm the installation. Android requires
this user approval; installation is not silent. Launch **CART-MZ** from the
app list. A real device or emulator is required to verify device-specific
startup, navigation, and installation behavior.

## Optional release signing

Never commit a keystore, passwords, or signing properties. Create a private release keystore outside the repository, then add these
repository Actions secrets:

- `ANDROID_KEYSTORE_BASE64`: base64-encoded keystore file
- `ANDROID_KEYSTORE_PASSWORD`: keystore password
- `ANDROID_KEY_ALIAS`: key alias
- `ANDROID_KEY_PASSWORD`: key password

Create it locally with `keytool -genkeypair -v -keystore
cart-mz-release.jks -alias cart-mz -keyalg RSA -keysize 4096 -validity 10000`.
Keep the resulting file outside the repository. Encode it with
`base64 -w 0 /secure/path/cart-mz-release.jks` and paste that output directly
into the `ANDROID_KEYSTORE_BASE64` secret; do not put the encoded value in a
tracked file.

To enable release signing, add a workflow step before Gradle runs that decodes
the secret into `$RUNNER_TEMP/cart-mz-release.jks` and writes that path to
`ANDROID_KEYSTORE_PATH` through `$GITHUB_ENV`. In
`android/app/build.gradle`, configure `signingConfigs.release` with
`storeFile file(System.getenv("ANDROID_KEYSTORE_PATH"))`,
`storePassword System.getenv("ANDROID_KEYSTORE_PASSWORD")`,
`keyAlias System.getenv("ANDROID_KEY_ALIAS")`, and
`keyPassword System.getenv("ANDROID_KEY_PASSWORD")`; then set the release
build type's `signingConfig` to `signingConfigs.release`. Build
`assembleRelease` and upload
`android/app/build/outputs/apk/release/app-release.apk` as a separate
artifact. Keep the keystore and all signing values in Actions secrets; the
current workflow intentionally produces only a debug APK.
