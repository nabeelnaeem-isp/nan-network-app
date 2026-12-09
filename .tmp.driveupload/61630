# NAN Network Android App (GitHub Actions Cloud Builder)

Zero-RAM cloud build: GitHub Actions compiles the `.apk` automatically so you do not need Android Studio on your laptop.

## How to Build the APK on GitHub
1. Create a free repository on GitHub (e.g. `nan-network-app`).
2. Extract this zip and upload **all files and folders** (including the hidden `.github` folder!) to the repository.
3. Open the **Actions** tab in your GitHub repository.
4. Click **Build NAN Network APK** -> **Run workflow** (or it starts automatically on push).
5. Wait ~2 minutes for the green checkmark, then open the completed run and download **NAN-Network-APK** from **Artifacts**.
6. Unzip it to get `NAN-Network-Portal.apk` and install it on your Android phone.

## Changing Server URL Later
When you connect a domain + HTTPS, edit `PORTAL_URL` in `app/build.gradle`:
```groovy
buildConfigField "String", "PORTAL_URL", "\"https://portal.yourdomain.com\""
```
Commit the change and GitHub Actions will build a new `.apk` automatically.
