# Expense Tracker (Android app)

A simple, minimal expense tracker. The app lives in `www/index.html` and is wrapped as an Android app with Capacitor. GitHub builds the APK for you, so nothing needs to be installed on your computer.

## Build the APK on GitHub

1. Create a new repository on GitHub and upload everything in this folder, including the hidden `.github` folder.
2. Open the **Actions** tab. If asked, click **I understand my workflows, go ahead and enable them**.
3. Select **Build Android APK**, then **Run workflow**. (It also runs on every push to `main`.)
4. When the run finishes (about 3 to 5 minutes), open it and download **expense-tracker-apk** from Artifacts.
5. Unzip it and copy `app-debug.apk` to your phone. Open it and allow installs from this source when Android asks.

## Using git instead of the web upload

```
git init
git add .
git commit -m "Expense tracker"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Change the app

- Edit `www/index.html`, commit, and the workflow builds a new APK.
- App name and ID: `capacitor.config.json`.
- Data is stored on the phone only (localStorage). Uninstalling the app clears it.

The debug APK is fine for personal use. A Play Store release needs a signed release build.
