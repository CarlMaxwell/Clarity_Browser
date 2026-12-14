<div align="center">

# Clarity Browser

**A simple, privacy-focused Android browser powered by Mozilla GeckoView and Jetpack Compose.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Engine](https://img.shields.io/badge/Engine-GeckoView-FF7139?logo=firefox-browser&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
## Acknowledgments
Built with development and release assistance from **Gemini**.

</div>

---

Clarity is a lightweight, open-source browser built to stay out of your way—focused on privacy, smooth everyday browsing, and useful essentials without the bloat. It's an independent project still growing, so feedback, bug reports, and ideas are always welcome.

## Features

- **GeckoView Engine** — Modern web compatibility with Strict Tracking Protection enabled by default and private browsing tabs.
- **Firefox WebExtensions** — Install and manage signed `.xpi` extensions from local files or direct URLs.
- **Encrypted Password Vault** — Hardware-backed local storage (`AES-256-GCM` via Android Keystore) with CSV/JSON import and autofill.
- **Smart Tab Management** — Memory-aware background tab hibernation and configurable auto-close schedules.
- **Clean Everyday Tools** — Floating bottom bar, Find in Page, Desktop Site toggle, pull-to-refresh, and fullscreen video.

## Download

Grab the latest signed APK from the **[Releases](../../releases)** page.

| Build | Best For |
| :--- | :--- |
| **`arm64-v8a`** | Most modern Android phones *(recommended)* |
| **`armeabi-v7a`** | Older 32-bit Android devices |
| **`x86_64`** | Android emulators & x86 Chromebooks |
| **`universal`** | Works on all devices *(larger download)* |

### APK Verification

You can verify official builds using [AppVerifier](https://github.com/soupslurpr/AppVerifier) or `apksigner` against this signing certificate fingerprint:

    SHA-256: 9A:7B:37:6E:F9:33:0C:E5:EA:58:60:46:24:DE:6E:97:0C:4F:97:DC:CD:14:4E:8D:BD:FC:6A:A2:89:DC:6A:E9

## Building from Source

1. Clone this repository and open it in **Android Studio**.
2. Let Gradle sync the GeckoView and Jetpack Compose dependencies.
3. Build or run the `debug` variant on a device or emulator.

## License

Clarity Browser is open-source software licensed under the [Apache License 2.0](LICENSE).
