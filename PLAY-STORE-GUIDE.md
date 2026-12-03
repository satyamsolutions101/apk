# MY LIBRARY for Android: build and publish to Google Play

The app is a native Android app (Java) that contains the same bookshelf UI and features, runs fully offline, and stores books inside the app. It was written without access to the Android SDK, so **the first build is the real test**. If it shows an error, send me the message and I will fix it.

## What you need
- A **Google Play developer account**: one-time US$25 (play.google.com/console). Note: new *personal* accounts must first run a closed test with a group of testers (currently 12 people for 14 days) before Google allows production release. Check the current rule in Play Console.
- A way to build: **Option A** (no installs, only a GitHub account) or **Option B** (Android Studio on a Windows/Mac/Linux computer).

## Before building: set your own app id
Edit `applicationId` in `app/build.gradle` and `namespace`, plus the folder/package name `com/yourname/mylibrary` if you want them matched. The app id must be unique on Google Play (e.g. `com.john.mylibrary`) and can never be changed after publishing. (The `namespace` can stay as it is if you only change `applicationId`.)

## Option A: build with GitHub (no Android Studio)
1. Create a new **private** repository on GitHub. Upload everything from this folder, including the hidden `.github` folder (easiest: unzip and drag all contents into the "uploading an existing file" page; if `.github` is skipped, use *Add file > Create new file* and type `.github/workflows/build.yml`, then paste the file).
2. Open the **Actions** tab. The build "Build Android app" starts by itself (about 5 minutes). If it fails, open it and send me the red error text.
3. When finished, open the run and download **MyLibrary-debug-apk**. Unzip, copy the `.apk` to your Android phone, tap it (allow "install unknown apps" once) to test the app.

## Make the signing key (once, keep it safe)
Google Play needs your upload to be signed. On a computer with Java (or Android Studio's terminal):
```
keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
```
Remember the passwords. **Back up `upload.jks` somewhere safe.** Never put it in the repository.

## Build the Play Store bundle with GitHub
1. Convert the key to text: Mac/Linux `base64 -i upload.jks | tr -d '\n'`; Windows PowerShell `[Convert]::ToBase64String([IO.File]::ReadAllBytes("upload.jks"))`.
2. In the repo: **Settings > Secrets and variables > Actions > New repository secret**. Add four secrets: `KEYSTORE_BASE64` (the text from step 1), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`upload`), `KEY_PASSWORD`.
3. **Actions > Build Android app > Run workflow**. When it finishes, download **MyLibrary-release-aab**. The `.aab` file inside is what Google Play wants.

## Option B: Android Studio
Open this folder in Android Studio, let it sync, then **Build > Generate Signed App Bundle / APK > Android App Bundle**, create the key there, and finish. The `.aab` appears in `app/release`.

## Publish
1. Play Console > **Create app** (name MY LIBRARY, App, Free).
2. Complete the dashboard tasks: privacy policy URL (a simple page saying nothing is collected), **Data safety = no data collected**, content rating, target audience, app category (Productivity).
3. Store listing: short and full description, **icon 512x512 (`play-store-icon-512.png` is included)**, a 1024x500 feature graphic, and at least 2 phone screenshots.
4. **Testing > Closed testing** (or Production if your account allows): create a release, upload the `.aab`, add testers, submit. Let Play App Signing stay on (default).
5. Review usually takes from a few hours to a few days.

## Updating later
Raise `versionCode` (1, 2, 3...) in `app/build.gradle`, rebuild, upload the new `.aab`.

## Behaviour on Android
- Tap an empty book: choose a PDF from your phone. **Import PDFs** (bottom) picks many at once and sorts them onto shelves by name.
- Tap a book: opens in your phone's PDF viewer. Long-press for replace / rename / share / delete; keep holding and drag to move.
- No remembered import folder and no "open file location" (Android does not allow it); use **Share / save a copy**.
- Books live in the app's private storage. Uninstalling the app or "Clear storage" deletes them; keep the original PDFs.
- Targets Android 7.0+. Google raises the required `targetSdk` every year; if Play Console complains, raise `compileSdk` and `targetSdk` in `app/build.gradle` and rebuild.
