# Floor0 updates

Official test downloads and PCK content updates for Floor0, a four-player first-person cooperative game made in Godot.

## Downloads

Open [the latest release](https://github.com/CodeWithYous/floor0-updates/releases/latest). Install **Floor0-Android.apk** on Android, or extract **Floor0-Windows.zip** and run Floor0.exe on Windows. This is a development build.

The APK/EXE includes a stable launcher. Install it once to enable future in-game content updates. Older builds without the launcher require this one-time installation.

## In-game updates

On startup, the launcher checks the latest stable release. An update button appears only for a newer compatible version. It downloads the correct platform PCK, verifies the byte size and SHA-256, stages it, then restarts the game. Interrupted downloads keep the existing game. Content versions are isolated in Photon matchmaking.

PCK releases must include these assets together:

- `update.json`
- `Floor0-android.pck`
- `Floor0-windows.pck`

Use numeric version tags such as `v0.2.1`. Do not mark normal updates as prereleases. Do not overwrite an existing version's pack.

Content API 1 supports scenes, scripts, UI, textures and levels. Engine, launcher, project-setting and native-library changes require new APK/EXE builds. Android restart still needs testing on the target phone. Offline startup remains available if update checking fails.

## Play

Choose online on each device, tap Ready on each client, then the room leader taps Start. Players enter the same test arena with synchronized capsule avatars. Solo mode also supports mobile joystick, camera drag and jump.

This repository distributes game builds and update metadata. The authoring project remains local. No account tokens or signing keys are included.
