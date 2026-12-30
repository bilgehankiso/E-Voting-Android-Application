[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-f059dc9a6f8d3a56e377f745f24479a46679e63a5d9fe6f495e02850cd0d8118.svg)](https://classroom.github.com/online_ide?assignment_repo_id=6550244&assignment_repo_type=AssignmentRepo)
# E-Voting Android Application

## Project Overview

An Android coursework application for configuring a two-choice election, registering users, recording votes, and
viewing vote totals.

## Features and Flow

- Login and account registration screens, plus a password-reset screen.
- An election screen reads election data and writes a selected choice's counter.
- An admin screen configures the election question and two choices; a results screen renders the totals as a pie
  chart.
- `LoginActivity` is the launcher activity.

## Technology Stack

- Java and Android; compile/target SDK 31 and minimum SDK 21.
- Android Gradle Plugin 7.0.3 and Gradle Wrapper 7.2.
- Firebase Authentication 21.0.1 and Realtime Database 20.0.2; AndroidX, Material Components, and
  MPAndroidChart.

## Repository Structure

- `app/src/main/java/com/example/e_voting/`: login, registration, election, admin, and results activities.
- `app/src/main/res/`: layouts, strings, and visual resources.
- `app/src/test/` and `app/src/androidTest/`: generated sample test classes.
- `app/build.gradle`, `gradlew`, and `settings.gradle`: Android build configuration.

## Setup and Run

Open the project in Android Studio with an Android SDK that includes API 31. Configure a Firebase Android app
and add its `google-services.json` under `app/` (it is not present in this repository). Then build or test:

```sh
./gradlew assembleDebug
./gradlew test
```

## Architecture and Integrations

Activities use Firebase Authentication for sign-in and Firebase Realtime Database for user and election records.
The project requires a Firebase project with matching authentication and database rules; its Firebase
configuration file is not included.

## Roadmap and Known Limitations

- The election data model is limited in the code to two choices and their counters.
- The included test classes are Android template examples, not election-flow coverage.
- No TODO/FIXME markers were found in the application source.

## Verification Required

Firebase project configuration and database rules must be supplied and reviewed by the project owner before a
working deployment can be verified. The available Git history contains only the initial snapshot.