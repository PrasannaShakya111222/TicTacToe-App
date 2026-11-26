# 📱 How to Run TicTac as an Android App

This guide explains how to download, configure, and build the **TicTac (Tic Tac Toe)** project as an Android application using Capacitor.

Follow these steps to generate your own APK.

## 📋 Prerequisites

Install the following software before starting:

- **Node.js:** [https://nodejs.org/](https://nodejs.org/)
- **Android Studio:** [https://developer.android.com/studio](https://developer.android.com/studio)
- **Java JDK:** A version compatible with the project's Gradle configuration.
- **VS Code:** [https://code.visualstudio.com/](https://code.visualstudio.com/)

> **Note:** Android Studio is recommended for installing the Android SDK and managing Android development tools.

## 🚀 Step 1: Clone the Repository

Open CMD or PowerShell and run:

```bash
git clone https://github.com/PrasannaShakya111222/TicTacToe-App.git
```

Navigate into the project:

```bash
cd TicTacToe-App
```

## 📦 Step 2: Install Dependencies

Install all required Node.js packages:

```bash
npm install
```

This installs the dependencies required by the TicTac project and Capacitor.

## 🔄 Step 3: Sync the Android Project

Run:

```bash
npx cap sync android
```

This synchronizes the web application files from the `www` folder with the Android project.

## 🤖 Step 4: Open the Android Project

Run:

```bash
npx cap open android
```

Android Studio will open the TicTac Android project.

Wait for Gradle synchronization and dependency downloads to finish.

## 🏗️ Step 5: Build the APK

In Android Studio:

1. Open the **Build** menu.
2. Select **Build Bundle(s) / APK(s)**.
3. Click **Build APK(s)**.
4. Wait for the build to complete.

## 📲 Step 6: Find Your APK

After a successful build, your APK will be available at:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

Transfer `app-debug.apk` to your Android phone and install it.

You may need to enable permission to install apps from unknown sources.

## 🔄 Updating the Application

If you modify the game files inside the `www` folder, run:

```bash
npx cap sync android
```

Then rebuild the APK using Android Studio.

## 🎮 Playing Without Building an APK

You can also play TicTac directly without Android Studio.

1. Download or clone this repository.
2. Open the `www` folder.
3. Open `index.html` in Chrome or another web browser.
4. Start playing\!

No Node.js or Android Studio is required for browser gameplay.

## 🛠️ Troubleshooting

**Java or Gradle errors:**

- Check your installed Java version.
- Ensure it is compatible with the project's Gradle configuration.

**Android SDK errors:**

- Make sure Android SDK is installed.
- Check your Android SDK configuration in Android Studio.

**Game not updating in Android:**

Run:

```bash
npx cap sync android
```

Then rebuild the APK.

---

## 🎉 Enjoy Playing TicTac\!
