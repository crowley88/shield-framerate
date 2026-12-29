# ShieldFrame — Nvidia Shield Auto Frame Rate Matcher

Android TV background service that inspects active media playback across the system via **Shizuku** (UID 2000 ADB shell) and automatically matches your Nvidia Shield display refresh rate.

## Features
- Simple 10-foot D-pad Android TV UI with an On/Off switch
- Excluded apps picker (automatically loads installed TV & media apps)
- Excluded frame rates checklist (23.976, 24, 25, 29.97, 30, 50, 59.94, 60 fps)
- Permanent foreground service with boot auto-start
- Automatic battery optimization exemption prompt on first launch
- Uses Shizuku privileged shell to read `dumpsys media_session`, `dumpsys SurfaceFlinger --timestats`, and `MediaCodec` logs, then switches display mode or triggers Shield's quick action

## Build the APK (2 Options)

### Option A — Build APK in GitHub Actions (No local Android Studio required)
1. Create a new GitHub repository and upload/push all files from this ZIP.
2. Open the **Actions** tab and run **Build Android TV APK**.
3. When it finishes, download the **ShieldFrame-debug-apk** artifact and unzip to get your `.apk`.

### Option B — Build locally with Gradle / Android Studio
```bash
gradle assembleDebug
```
The compiled APK is saved at:
`app/build/outputs/apk/debug/app-debug.apk`

## Install & Configure on Nvidia Shield TV
1. Enable Developer Options & Network/USB Debugging on your Shield.
2. Sideload the APK:
   ```bash
   adb connect <SHIELD_IP>:5555
   adb install -r app-debug.apk
   ```
3. Install **Shizuku** on your Shield and start it via Wireless Debugging or ADB:
   ```bash
   adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh
   ```
4. Open **ShieldFrame** on your Shield, allow the battery optimization exemption, and grant Shizuku permission.

## Default Configuration Baked into This Build
- Package ID: `com.shieldframe.app`
- Enabled by default: `true`
- Start on boot: `true`
- Trigger method: `display_mode`
- Restore default Hz on stop: `true` (59.94 Hz)
- Poll interval: `1500 ms` · Debounce: `2 s`
- Excluded packages: org.xbmc.kodi, com.spotify.tv.android, com.nvidia.tegrazone3
- Excluded frame rates: 60.000
