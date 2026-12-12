# AnEn - Seamless Vocabulary Saver

![Build Debug APK](https://github.com/fearonin/AnEn/actions/workflows/build.yml/badge.svg)
![Android SDK](https://img.shields.io/badge/Android%20SDK-34-green)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9.22-blue)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)

**AnEn** is a lightweight, native Android utility designed to help you seamlessly save unfamiliar words in multiple languages while reading in browsers, e-readers, or any other app. It features a non-intrusive overlay and provides flexible, metadata-rich export options compatible with popular flashcard applications.

## 📸 Screenshots

**Main Interface & Export Options**
<p align="center">
  <img src="screenshots/main_ui.png" width="250" alt="Main UI" />
  <img src="screenshots/export.png" width="250" alt="Export Menu" />
  <img src="screenshots/app_themes.png" width="250" alt="Themes" />
</p>

**Database Management & Invocation**
<p align="center">
  <img src="screenshots/languages.png" width="250" alt="Languages" />
  <img src="screenshots/sources.png" width="250" alt="Sources" />
  <img src="screenshots/invocation_methods.png" width="250" alt="Invocation" />
</p>

## ✨ Features

*   **Multi-Language & Multi-Source Support:** Organize your vocabulary by languages (English, Russian, Spanish, German, Japanese, Chinese, Korean, and more) and track exactly where you found each word (e.g., specific books, movies, or articles).
*   **Flexible Invocation Methods:** Trigger the word-saving overlay either by swiping up from the edge of the screen or by using a convenient Quick Settings Tile.
*   **Multi-App Targeting:** Select multiple specific apps (e.g., your favorite reader and browser) where the swipe overlay should be active.
*   **Smart Animations:** The input window appears and disappears smoothly, following the trajectory of your swipe.
*   **Advanced Word Manager:** Search, review, and delete specific words. Includes a secure "Clear Data" feature with multiple confirmation steps to prevent accidental data loss.
*   **Offline Database:** Uses a local SQLite database to store words, languages, sources, timestamps, and export statuses.
*   **Advanced Export & Import:** 
    *   Export only new words or your entire database.
    *   Choose custom delimiters (Tab, Comma, Semicolon, etc.).
    *   **Metadata Export:** Optionally include hidden metadata (timestamps, language, source) at the end of the file. If you reinstall the app, importing this file will perfectly restore your entire history!
    *   **Smart Import:** Import files with or without metadata. The app will automatically detect and prompt you to create any missing languages or sources found in the file.
*   **Themes & Localization:** 6 built-in color themes (Monochrome, Light, Green, Cyan, Red, Purple) and full UI localization.
*   **Privacy First:** No internet permissions required. All your data stays strictly on your device.

## 🚀 How It Works

AnEn uses core Android system APIs to achieve a seamless experience without draining your battery:

1.  **`AccessibilityService`:** Continuously monitors window state changes to detect which app is currently in the foreground.
2.  **`WindowManager`:** When a target app is active, it places a transparent view over the navigation bar or uses a Quick Settings Tile to trigger the input overlay.
3.  **`SQLiteOpenHelper`:** Manages local storage efficiently with a relational structure (Languages -> Sources -> Words) without the overhead of heavy ORM libraries.
4.  **Coroutines:** File import/export operations and complex database queries are handled in the background to keep the UI perfectly smooth.

## 🛠️ How to Build & Run Locally

To build this project locally, you will need **Android Studio (Hedgehog or newer)** and **JDK 17**.

1.  Clone the repository:
   ```bash
   git clone https://github.com/fearonin/AnEn.git
   ```
2.  Open the project in Android Studio.
3.  Let Gradle sync the dependencies.
4.  Connect your Android device (API 26+) or start an emulator.
5.  Click **Run** or execute:
   ```bash
   ./gradlew assembleDebug
   ```

The compiled APK will be located in `app/build/outputs/apk/debug/`.

## 📱 How to Use

1.  **Initial Setup:** On the first launch, add the languages you want to learn and create your initial sources (e.g., "Default", "Book", "Movie").
2.  **Permissions:** Open the app and grant **Display over other apps** and **Accessibility Service** permissions. The UI will unlock once permissions are granted.
3.  **Select Targets:** Tap "Select Target App" and check the apps where you want the swipe overlay to work.
4.  **Enable Service:** Turn on the global "Enable / Disable Service" toggle.
5.  **Save Words:** Open a target app, invoke the overlay (via swipe or tile), select the desired language/source directly in the input window, type the word, and press "Done".
    *   *The window turns gray if the word is new.*
    *   *The window stays black if the word is a duplicate in that specific language.*
6.  **Manage & Export:** Use the **Clear** button on the main screen to manage your words. Tap **Export** or **Export All** to save your words. Apply language/source filters, choose your delimiter, and export the `.txt` file to import into your favorite flashcard app.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/fearonin/AnEn/issues).

## 🧩 The Polyglot Ecosystem

**AnEn** is designed for quick, on-the-go capture. But what happens when you want to review, fix, and export those words to Anki?

Meet **[PolyMesher](https://github.com/fearonin/PolyMesher)** — the ultimate desktop companion for your vocabulary.

### Why use both?
*   **AnEn (Mobile):** Use it seamlessly while reading on your phone to capture unfamiliar words in seconds without breaking your focus.
*   **PolyMesher (Desktop):** Sync your exported `.txt` files to your PC to validate your cards, fix any missing tabulations (preventing Anki import errors), and visually manage your Note Types.

**The Workflow:**
1. Read on your phone and capture words with **AnEn**.
2. Export the `.txt` file to your computer.
3. Import into **PolyMesher** to validate, deduplicate, and generate perfect Anki-ready files.
4. Import into Anki with zero errors.

## 📄 License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0). See the [LICENSE](LICENSE) file for details.

## 🤝 Credits

Created and maintained by **fearonin**.