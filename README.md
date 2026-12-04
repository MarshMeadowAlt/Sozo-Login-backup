> **Backup/clone of [MarshMeadow/Sozo-Login](https://github.com/MarshMeadow/Sozo-Login)** — mirrored copy for archival; development happens on the original repo.

---

> **Backup/clone of [MarshMeadow/Sozo-Login](https://github.com/MarshMeadow/Sozo-Login)** — mirrored copy for archival; development happens on the original repo.

---

Please Note: This repo may have moved..

# Sozo Login

A Kotlin Android application for authenticating into the Sozo ecosystem. The project is structured as a modern Jetpack app with navigation, GraphQL data access, Firebase integration, persistent user settings, and QR-based sign-in flows.

## Overview

This repository contains the Android client for the Sozo login experience. It uses a modular app structure with separate layers for UI, data, networking, and dependency injection, and it is configured with Gradle, AndroidX, Firebase, and Apollo GraphQL.

## Features

- Android app built with Kotlin
- Jetpack Navigation for screen flow
- Material Design UI
- Apollo GraphQL client for API communication
- Firebase Realtime Database integration
- Data persistence via DataStore Preferences
- QR code scanning support using CameraX and ML Kit
- Browser-based sign-in flow
- Dependency injection with Koin
- Image loading with Coil
- OkHttp networking layer

## Tech Stack

- Kotlin
- Android SDK 36
- Gradle Kotlin DSL
- Jetpack Navigation
- Lifecycle / ViewModel / Fragment
- Material Components
- Koin
- Apollo GraphQL 3.7
- Firebase BOM
- CameraX
- ML Kit Barcode Scanning
- DataStore Preferences
- OkHttp
- Coil

## Project Structure

```text
Sozo-Login/
├── app/
│   ├── src/
│   │   ├── androidTest/       # Instrumentation tests
│   │   ├── main/
│   │   │   ├── java/com/azamovme/sozotvlogin/
│   │   │   │   ├── app/        # Application startup
│   │   │   │   ├── data/       # Models, parsers, prefs, repositories
│   │   │   │   ├── di/         # Dependency injection setup
│   │   │   │   ├── network/    # API/client logic
│   │   │   │   ├── ui/         # Screens, QR flow, widgets
│   │   │   │   ├── MainActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── layout/     # XML layouts
│   │   │   │   ├── navigation/ # Navigation graph
│   │   │   │   ├── values/     # Strings, themes, colors
│   │   │   │   ├── xml/        # XML resources
│   │   │   │   └── ...
│   │   └── test/              # Unit tests
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle.kts
├── .gitignore
├── gradle/
└── ...
```

## Android app configuration

The app is configured as:

- Application ID: `com.azamovme.sozotvlogin`
- Min SDK: 24
- Target SDK: 36
- Compile SDK: 36
- Java/Kotlin target: 11
- ViewBinding enabled

## Prerequisites

Before building the app, make sure you have:

- Android Studio
- JDK 11
- Android SDK with API 36
- A Firebase configuration file (`google-services.json`) for Firebase integration

## Setup

1. Clone the repository:

```bash
git clone https://github.com/Sozo-app/Sozo-Login.git
cd Sozo-Login
```

2. Open the project in Android Studio.

3. Ensure the Android SDK and required dependencies are installed.

4. Add Firebase configuration:

```text
app/google-services.json
```

5. Sync Gradle files and build the project.

## Run the app

### Using Gradle

```bash
./gradlew assembleDebug
```

Or run the app directly from Android Studio using the configured Android emulator or device.

## Notes

This project is structured around a navigation-based mobile authentication flow and includes QR login support as part of the app UI and underlying services. It uses Koin for dependency management, Apollo for GraphQL communication, and Firebase for real-time backend integration.

## Contributing

Contributions are welcome. If you want to improve the flow, add screens, or refactor the data/network layers, open an issue or submit a pull request with a focused change set.

## License

This repository does not currently show a license file in the root. If you plan to distribute or reuse this project, confirm the intended licensing terms before publishing or integrating it into another project.
````