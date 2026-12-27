# BIKE CALC — Android project

A lightweight motorcycle mileage and expense tracker built with Kotlin and Jetpack Compose.

## Features
- English, Hindi and Bengali interface
- Mileage calculator (km/L)
- Trip fuel-cost estimate and estimated cost per kilometre
- Local fuel log and expense history
- Dashboard totals and current-month spending summary
- Maintenance checklist that remembers checked items
- Data stored locally on the device; no account or network permission required

## Build without Android Studio
Use the GitHub Actions workflow in `.github/workflows/android.yml`:
1. Upload the contents of this project to a GitHub repository on branch `main`.
2. Open **Actions** → **Build BIKE CALC APK**.
3. Run the workflow (or push a commit to `main`).
4. Download the `BIKE-CALC-debug-APK` artifact from a successful run.
5. Extract the artifact ZIP to get `app-debug.apk`.

The workflow produces a debug APK for testing, not a Play Store production release. To publish on Google Play, create a properly signed release AAB and protect its signing key.

## App details
- Application ID: `in.bikecalc.app`
- Version: `1.1.0` (version code 2)
- Minimum Android: 7.0 (API 24)
- Compile/target SDK: 35
