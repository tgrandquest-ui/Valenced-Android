# Valenced Cross-Platform Build Foundation

This is a buildable Android shell and desktop foundation for a future Rust-based Valenced-compatible client.

## Important status
- Android: minimal native Android app shell; GitHub Actions builds a debug APK.
- Desktop: Tauri 2 scaffold/configuration is included as a separate next-stage target.
- Plugin compatibility: NOT implemented in this shell yet. Existing Valenced plugins require the JavaScript/Hermes runtime and Android-native bridge.
- Discord integration: NOT implemented. This is not yet a Discord client and does not log in to Discord.

## Build Android APK
1. Open **Actions** and run **Build Android APK** (or push to the `main` branch).
2. Download the `valenced-android-debug-apk` artifact from the completed workflow.
3. Install the APK on Android. It is a debug build, not a Play Store release.

## Local Android build
Requires JDK 17 and Android SDK. From `android/`:
```bash
gradle assembleDebug
```

## PC build
The `desktop/` folder is the Tauri 2 desktop shell foundation. It requires Rust, Node.js, and the platform's Tauri prerequisites. It is not yet connected to a Discord client runtime.

## License
This starter is an independent scaffold. Before adapting Valenced source, preserve the applicable GPL/AGPL notices and comply with their licenses.
