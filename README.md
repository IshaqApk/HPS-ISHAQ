# DEBITAGE HPS — Android project

Offline-first Android application (Kotlin + WebView) with a local calculator and workbook-derived tables.

## Generate the APK on Windows, macOS or Linux

1. Install Android Studio and Android SDK Platform 35.
2. Open this project folder in Android Studio.
3. Allow Gradle sync to finish and install any requested components.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK is normally generated at `app/build/outputs/apk/debug/app-debug.apk`.

## Generate the APK automatically with GitHub Actions

A workflow is included at `.github/workflows/build-apk.yml`.

1. Create a GitHub repository and upload the contents of this project folder to it.
2. Open the repository's **Actions** tab and enable workflows if GitHub asks.
3. Run **Build DEBITAGE HPS APK** using **Run workflow** (or push to `main`/`master`).
4. When the run finishes successfully, open the run and download the artifact named **DEBITAGE-HPS-debug-APK**.
5. Extract the artifact; it contains `app-debug.apk`, which can be installed on Android.

The GitHub workflow builds a debug APK for testing. A release APK signed with a private signing key is a separate step and should only be prepared with a keystore controlled by the app owner.

## Calculation behavior

The mobile version converts profile lengths to 6400 mm bars, joint lengths to metres, and accessories using the CP coefficient; resulting quantities are multiplied by the requested production quantity.

## Validation limitation

The workbook contains inconsistent labels, formulas and lookup relationships in some areas. This project is an initial implementation, not a certified production replacement. Compare representative cases against the original Excel workbook and validate all 14 H.31/H.36 configurations, door/window options, couvre-joint and reinforcement before workshop use.
