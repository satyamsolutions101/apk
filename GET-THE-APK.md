# Get a test APK for your Android phone (about 10 minutes, free)

GitHub will build the APK for you. You do not install anything.

1. Go to github.com and sign in (or create a free account).
2. Click **+** (top right) > **New repository**. Name: `my-library`. Choose **Private**. Click **Create repository**.
3. Click **uploading an existing file**.
4. Unzip `MY-LIBRARY-android-project.zip` on your computer. Open the `android` folder and drag **everything inside it** into the GitHub page (the `app` folder, `build.gradle`, `settings.gradle`, `gradle.properties` and the other files). Click **Commit changes**.
5. Create the build recipe (GitHub web upload skips hidden folders, so do this by typing it):
   - Click **Add file > Create new file**.
   - In the name box type exactly: `.github/workflows/build.yml` (typing the `/` creates the folders).
   - Open `build.yml.txt` from the unzipped folder, copy all of it, paste it into the big box.
   - Click **Commit changes**.
6. Click the **Actions** tab. A run called "Build Android app" starts by itself. Wait for the green tick (about 5 minutes). If you see a red cross, open it and send me a screenshot or the red error text.
7. Click the finished run, scroll to **Artifacts**, and download **MyLibrary-debug-apk** (a zip).
8. Unzip it and send the `.apk` file to your phone (email, Google Drive, USB cable or WhatsApp to yourself).
9. On the phone, tap the `.apk`. If Android asks, allow **Install unknown apps** for the app you opened it from (Chrome, Files, WhatsApp...). Tap **Install**, then **Open**.

Things to check on the phone:
- Tap an empty book and choose a PDF: the book takes the PDF's name.
- Tap the book: the PDF opens in your phone's PDF viewer.
- Long-press a book: rename / replace / share / delete. Keep holding and drag to move it.
- **Import PDFs** at the bottom: pick several, they sort onto shelves by name.
- Close the app completely and reopen it: your books should still be there.
- Switch on airplane mode: everything should still work.

Google Play Protect may say "unrecognised app" for a test APK. That is normal for a self-built app; tap **Install anyway**.

This test APK is for trying the app. For the Play Store you need the signed `.aab` described in `PLAY-STORE-GUIDE.md`.
