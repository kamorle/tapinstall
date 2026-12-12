# TapInstall

**One-tap installs for downloaded APKs.**

Android won't show the system installer in the "Open with" sheet when an app hands you a downloaded APK — and some third-party installers can't even read files handed to them that way ("Unable to open file contents"). TapInstall fixes that.

## How it works

1. Download an APK (from a chat, a browser, anywhere).
2. Tap **Open** and pick **TapInstall** (choose "Always" if offered).
3. TapInstall copies the file somewhere readable, checks it's really an APK, and hands it straight to the system install screen.

That's it. No digging through a file manager.

## Safety

- TapInstall **verifies** the file is a genuine APK (a valid `AndroidManifest.xml` inside) before launching anything. Non-APK files get a "not an APK" message and nothing is installed.
- It installs nothing itself — the standard Android install screen always makes the final call, with its normal permissions prompt.
- Google Play Protect will flag TapInstall as a "harmful app" when you first install it. That's expected for *any* app that can install other apps (the permission matches a known malware pattern). TapInstall is open source — read the code, build it yourself, and use "Install anyway" only if you trust what you read.

## Install

Grab `TapInstall.apk` from the [latest release](../../releases/latest), install it, and the first time it hands an APK to the installer, allow "install apps" for TapInstall once.

Requires Android 8.0+ (minSdk 26).

## Build

Plain Kotlin Android app, framework Activity, one dependency (AndroidX Core for FileProvider). Standard Gradle build:

```
./gradlew assembleDebug
```

## Why it exists

Built as a companion tool for **Keepbyte** — a private, fully offline AI companion app — after one too many trips through a file manager. If TapInstall saves you time too:

☕ [Buy me a coffee](#) <!-- link goes live with the creator page -->

## Licence

MIT — see [LICENSE](LICENSE).
