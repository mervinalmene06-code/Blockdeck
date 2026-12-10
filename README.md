# Blockdeck

Android launcher for **your own legitimate Minecraft: Bedrock Edition APK**. It runs the game without installing it and loads native mods such as `SAVEIR_CLIENT.so`.

Fork of [LiteLDev/LeviLauncher-Android](https://github.com/LiteLDev/LeviLauncher-Android) (LeviMC team), Apache License 2.0 (`LICENSE`). Not affiliated with Mojang, Microsoft or LeviMC.

## Changes from LeviLauncher
- New name and package id `com.blockdeck.launcher`; installs next to LeviLauncher.
- No Google Play Store check, so it works on phones without Google services (e.g. Huawei).
- Discord Rich Presence removed: the Discord Social SDK is not redistributable, so `libdiscord_partner_sdk.so` is a no-op stand-in that only lets the bundled `libgxcore.so` load.
- Update check points at this repo.

## Build
Push to `main` or run the workflow. Download the `Blockdeck-apk` artifact (the universal APK works on most phones).

## Status
Based on LeviLauncher-Android main. Not yet tested on a device.
