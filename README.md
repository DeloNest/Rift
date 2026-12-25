<p align="right"><strong>English</strong> | <a href="README.ar.md">العربية</a></p>

# Rift Launcher

A minimalist, categorized Android launcher built with Kotlin, Jetpack Compose, and Material 3. Designed for 120Hz displays, full RTL Arabic and LTR English support, and offline-first privacy.

## Features

- **Categorized App Drawer:** Automatic classification of installed apps into 6 core categories (General, Communication, Internet, Games, Media, Utilities) with a bottom floating navigation bar for one-handed use.
- **Arabic and Multilingual Fuzzy Search:** Damerau-Levenshtein matching with Arabic text normalization (diacritics, tatweel, letter normalization) responding in under 16ms.
- **Material 3 Theme:** Dynamic color support (Material You), smooth motion transitions, and dark/light mode switching.
- **Direct Updates:**
  - Compatible with [Obtainium](https://github.com/ImranR98/Obtainium) for automatic background updates.
  - Built-in updater querying GitHub Releases directly without Google Play Services.
- **Privacy and Performance:** No ads, no trackers, no background network requests outside opt-in update checks, and cold launch under 250ms.

## Installation and Updates

### Method 1: Obtainium (Recommended)
1. Install [Obtainium](https://github.com/ImranR98/Obtainium/releases) on your Android device.
2. Add this repository URL:
   ```text
   https://github.com/DeloNest/Rift
   ```
3. Obtainium tracks new releases and installs updates automatically.

### Method 2: Direct APK Download
Download the latest APK from [Releases](https://github.com/DeloNest/Rift/releases/latest).

## Technical Stack

- **UI:** Jetpack Compose with Material 3
- **Architecture:** Modular Clean Architecture (22 Gradle modules)
- **Dependency Injection:** Dagger Hilt
- **Storage:** Room and Proto DataStore
- **Concurrency:** Kotlin Coroutines and Flow
- **Build:** Gradle 9.3.1, AGP 9.1.1, Kotlin 2.3.0, KSP 2.3.0
- **Target:** Android 8.0+ (`minSdk 26`, `targetSdk 36`, `compileSdk 37`)

## License

All rights reserved. See [LICENSE](LICENSE).
