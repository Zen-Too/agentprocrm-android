# AgentPro CRM

**Independent CRM & Policy Workspace** for insurance agents in India.

AgentPro CRM is an Android productivity app for managing client relationships, insurance policies, follow-ups, and daily work in one place.

## Features

- Customer profiles and family groups
- Lead and policy tracking
- Premium due and follow-up reminders
- Document scanning with on-device OCR
- Tasks, search, reports, and commission analytics
- AI assistant and cloud sync through Firebase

## Download the APK

[Download app-debug.apk directly](https://github.com/Zen-Too/agentprocrm-android/releases/download/v0.1.0-debug/app-debug.apk) from the [public release](https://github.com/Zen-Too/agentprocrm-android/releases/tag/v0.1.0-debug). No GitHub account is required.

This is a debug build intended for testing. Android may ask you to allow installation from your browser or file manager. The CI workflow currently builds with Android SDK 36.

## Project source

Download and extract [agentprocrm-source.zip](https://github.com/Zen-Too/agentprocrm-android/blob/main/agentprocrm-source.zip). Open the extracted project in Android Studio. The project uses Kotlin, Jetpack Compose, Gradle, and Firebase.

For local builds, use Gradle 9.3.1 and the Android SDK version specified in app/build.gradle.kts. The GitHub Actions workflow adjusts the extracted project to SDK 36 during CI builds. Firebase-backed features require a matching Firebase project configuration.

## Independence notice

AgentPro CRM is an independent productivity tool. It is not affiliated with, endorsed by, or owned by LIC of India.
