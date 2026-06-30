# MyApp

A minimal native Android starter app built with Kotlin and Jetpack Compose.

## Requirements

- [Android Studio](https://developer.android.com/studio) (Hedgehog or newer) or the Android SDK + JDK 17 installed standalone
- Android SDK Platform 34

## Running

1. Open this project in Android Studio, or build from the command line:

   ```bash
   ./gradlew assembleDebug
   ```

2. Install on a connected device or emulator:

   ```bash
   ./gradlew installDebug
   ```

The app shows a single screen with a counter button (`MainActivity.kt`).

## Project structure

- `app/src/main/java/com/example/myapp/MainActivity.kt` — app entry point and UI (Jetpack Compose)
- `app/src/main/AndroidManifest.xml` — app manifest
- `app/src/main/res` — resources (strings, theme, launcher icon)
- `app/build.gradle.kts` — module build config (min SDK 24, target/compile SDK 34)
