# FITPRO Android starter

This is an Android Studio Kotlin + Jetpack Compose starter for FITPRO.

## Current contents
- Dark black-and-green interface
- Home, Workouts, Progress and Premium screens
- Session counter for the current app session
- Displayed subscription prices: KSh 300/month and KSh 2,500/year
- Package ID: `com.fitpro.app`
- compileSdk/targetSdk: 36

## Important: not production-ready yet
This source project is a starting point, not a finished commercial app.
It has no user accounts, cloud database, persistent progress, subscription
checkout, server-side entitlement validation, privacy-policy URL, or signed
release bundle. The Premium screen does not collect money.

## Build in Android Studio
1. Install a current stable Android Studio and Android SDK.
2. Open this folder as a project.
3. Allow Gradle sync and install any requested SDK components.
4. Run on an Android emulator or test device.
5. Fix and test any build issues against the current stable Android Gradle Plugin.
6. Before release, create a signed Android App Bundle (.aab), not just a debug APK.

## Required production work
- Add authentication and account recovery.
- Add a secure backend and database; do not store passwords or payment secrets in the app.
- Integrate the current Google Play Billing Library for subscriptions.
- Verify purchase tokens securely on a backend and handle renewals, cancellations,
  grace periods, refunds and account restoration.
- Persist workout/progress data with clear user consent.
- Publish a privacy policy and complete Data safety, content rating, target audience,
  ads and health-app declarations accurately.
- Test accessibility, crashes, offline behavior, security and subscription flows.
- Provide support contact details and account/data deletion where applicable.

## Suggested launch configuration
- App title: FITPRO
- Package: com.fitpro.app (package IDs are permanent once published)
- Monetization: free download with optional subscriptions
- Monthly price: KSh 300
- Annual price: KSh 2,500
- Theme: black and green

Do not upload this starter to production until the missing production work is complete.
