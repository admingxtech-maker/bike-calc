# BIKE CALC — Cloud APK build

This repository is configured to build the BIKE CALC Android app in GitHub Actions.
You do not need Android Studio or a local Android SDK.

## Upload this project to GitHub

1. Sign in to https://github.com/ and create a new repository named `bike-calc`.
2. Choose **Public** or **Private**. Either works.
3. Do not initialize it with a README, license, or `.gitignore` if you are uploading this ZIP as the initial project.
4. Download and extract this ZIP.
5. On the new repository page, choose **Add file → Upload files**.
6. Upload the *contents* of the extracted folder, including the hidden `.github` folder and its `workflows/android.yml` file. Do not upload only the outer folder.
7. Commit the upload to the `main` branch.

## Run the build

- Open the repository's **Actions** tab.
- Select **Build BIKE CALC APK** in the left sidebar.
- If the workflow has not run automatically, choose **Run workflow → Run workflow**.
- Wait for the job to finish successfully (usually a few minutes).
- Open the completed workflow run.
- Scroll to **Artifacts** and download `BIKE-CALC-debug-APK`.
- Extract the downloaded artifact ZIP. It contains `app-debug.apk`.

## Install on your Android phone

1. Download `app-debug.apk` to your phone.
2. Open it from Downloads.
3. If Android asks, allow your browser or file manager to install unknown apps.
4. Tap Install.

Only install APKs built from a repository you control and trust. This is a **debug APK** for testing, not a Play Store release. It is not a Play App Signing / production-signed release.

## Workflow file

The included `.github/workflows/android.yml`:
- Uses Ubuntu hosted runners
- Sets up JDK 17 and Android SDK API 35
- Installs Gradle 8.9
- Runs `:app:assembleDebug`
- Uploads the resulting APK as a downloadable GitHub Actions artifact

## Project details

- App name: BIKE CALC
- Package: `in.bikecalc.app`
- Version: 1.0.0
- Minimum Android: 7.0 (API 24)
- Languages: English, Hindi, Bengali
