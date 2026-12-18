# StudyPocket 📚⏱️

**StudyPocket** (`com.studypocket.offline`) is a lightweight, **100% offline Android study companion** built with Kotlin, XML, Material 3, and ViewBinding. Designed for distraction-free studying with zero ads, zero tracking, and no accounts required.

---

## ✨ Key Features

- **⏱️ Foreground Focus Timer (`TimerService`):** Reliable background countdown (`15m`, `25m`, `45m`, `60m`) with an automatic **5-minute rest break**, **Keep screen awake while studying** toggle, and **custom study subjects** (`+ Add`).
- **📅 Study Plan & Exam Countdown:** Track upcoming exam dates, manage your daily study checklist, and see a live **Due Today** flashcards summary card.
- **📝 Smart Notes & Spaced Repetition Flashcards:** Create, search, and filter study notes by subject with tap-to-edit cards, plus built-in spaced repetition flashcard review (**Again / Good / Mastered**).
- **📊 Progress Tracking & Offline Backup:** Monitor your daily study goal, study streaks, and subject time breakdown—plus export or restore all data anytime via **offline JSON backup** (`CreateDocument` / `OpenDocument`).
- **🔒 100% Private & Offline:** All data stays locally on your device (`SharedPreferences`). Zero ads, zero analytics, and no user accounts.

---

## 📲 Download & Install (Android 8.0+)

1. Go to the **[Latest Release (v1.0.0)](releases/latest)**.
2. Under **Assets**, tap **`app-release.apk`** to download.
3. Open the downloaded file on your Android phone (if prompted, tap **Settings > Allow from this source**).

---

## 📸 Screenshots

| Focus Timer | Study Plan | My Notes & Flashcards | Progress |
| :---: | :---: | :---: | :---: |
| ![Focus Timer](IMG_20261218_214226.jpg) | ![Study Plan](IMG_20261218_214303.jpg) | ![My Notes](IMG_20261218_214337.jpg) | ![Progress](IMG_20261218_214406.jpg) |

---

## 🛠️ Tech Stack

- **Language:** Kotlin
- **UI:** XML Layouts, Material Design 3, ViewBinding
- **Architecture & Storage:** Foreground `Service`, `SharedPreferences` (JSON serialization), Android Storage Access Framework (`CreateDocument` / `OpenDocument`)

---

## 🛡️ Privacy Policy

StudyPocket operates **100% offline** and collects, transmits, or shares **zero personal data**. All timers, subjects, notes, flashcards, and progress stats remain exclusively on your device unless you manually export a JSON backup file.
