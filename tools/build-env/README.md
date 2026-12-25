# AuraShield HyperCore — Build Environment

This module prepares and verifies the Android/Flutter build toolchain on a GitHub-hosted Ubuntu runner.

## Included tools

- Eclipse Temurin JDK 21
- Gradle CLI 8.14
- Android SDK command-line tools, platform-tools, Android platforms 35 and 36, build-tools 35.0.0 and 36.0.0
- Flutter stable SDK
- Dart SDK (bundled with Flutter)

## Run it

1. Open the repository's **Actions** tab.
2. Select **Prepare Gradle CLI + Flutter SDK**.
3. Press **Run workflow**.
4. Open the completed run and download **AuraShield-HyperCore-Build-Environment-Report**.

## Important

This workflow installs the tools on a temporary GitHub-hosted runner and verifies their versions. It does not install them permanently on your phone, server, or repository. GitHub-hosted runners are recreated for each run and are subject to GitHub Actions usage limits.

For iOS IPA builds, a macOS runner with Xcode and the required Apple signing credentials is needed. This toolchain is for Android and Flutter/Web workflows.
