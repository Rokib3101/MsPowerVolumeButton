# MS Power & Volume Button 📱⚡

[![GitHub release](https://img.shields.io/github/v/release/Rokib3101/MsPowerVolumeButton?style=flat-square&include_prereleases)](https://github.com/Rokib3101/MsPowerVolumeButton/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Android MinSDK](https://img.shields.io/badge/MinSDK-21%20(Lollipop)-green.svg?style=flat-square)](https://developer.android.com/about/versions/lollipop)
[![Platform](https://img.shields.io/badge/Platform-Android-brightgreen.svg?style=flat-square)](https://developer.android.com)

**MS Power & Volume Button** is a lightweight, privacy-focused Android utility application designed to help users lock their screen, open the system power menu, and manage audio volume without relying on physical hardware buttons.

If your physical power or volume buttons are broken, worn out, stiff, or simply hard to reach, this app provides a fast, reliable software-based alternative.

---

## 🌟 Key Features

- **🔒 Instant Screen Lock:** Turn off and lock your device screen instantly with a single tap using Android Device Administrator or Accessibility Service.
- **⚡ Quick Power Menu:** Open the system power menu (`GLOBAL_ACTION_POWER_DIALOG`) instantly without holding down physical buttons.
- **🔊 Volume Control & Management:** Easily access and adjust sound levels and display the system volume UI dialog.
- **🚀 App Shortcuts (Quick Actions):** Long-press the app icon on your home screen for quick shortcuts to:
  - Power Menu
  - Volume Control
  - App Settings / Status
- **🔋 Lightweight & Efficient:** Built with clean native Kotlin code with zero ads, zero tracking, and minimal battery overhead.

---

## 📋 GitHub Repository Description (About)

Use the following summary when setting up or updating your GitHub repository description:

> **Description:** A lightweight, privacy-focused Android utility app to lock your screen, open the power menu, and manage volume without physical hardware buttons. Built with Kotlin.
> **Website:** *[Optional link to APK release or personal portfolio]*
> **Topics:** `android`, `accessibility-service`, `device-administrator`, `kotlin`, `utility-app`, `broken-buttons`, `screen-off`

---

## 🛠️ Permissions & How It Works

To perform global system actions, the app utilizes standard Android APIs:

1. **Accessibility Service (`ScreenOffAccessibilityService`):**
   - Used to trigger system-level actions such as showing the power menu (`GLOBAL_ACTION_POWER_DIALOG`) and locking the screen across various Android versions.
2. **Device Administrator (`DeviceAdminReceiver`):**
   - Used as an optional, highly secure method to instantly lock the device screen (`DevicePolicyManager.lockNow()`).

> **Privacy Guarantee:** This app does **not** collect, store, or transmit any personal data. Permissions are strictly used for physical button emulation features.

---

## 📱 Tech Stack & Architecture

- **Language:** [Kotlin](https://kotlinlang.org/)
- **UI:** Android Views (XML, AppCompat, Material Components)
- **Core APIs:**
  - `AccessibilityService`
  - `DevicePolicyManager`
  - `ShortcutManager`
  - `AudioManager`

---

## 📥 Getting Started & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rokib3101/MsPowerVolumeButton.git
   ```
2. **Open in Android Studio:**
   - Launch [Android Studio](https://developer.android.com/studio).
   - Select **Open an Existing Project** and choose the cloned folder.
3. **Build & Run:**
   - Connect your Android device (with USB debugging enabled) or start an emulator.
   - Run the `:app:assembleDebug` task or click **Run** in Android Studio.

---

## 🤝 Contributing

Contributions, bug reports, feature requests, and pull requests are warmly welcome!
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git origin push feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the [MIT License](LICENSE). See [LICENSE](LICENSE) for more information.
