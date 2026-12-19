# GBN Mobile

Android native app built with Kotlin and Gradle.

## Build locally

Requirements: JDK 17 and Android SDK (API 35).

```bash
gradle assembleDebug
```

The debug APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions

The Android CI workflow builds a debug APK on pushes to `main` or `master`, pull requests, and manual runs. Download the APK from the workflow run's **Artifacts** section.
