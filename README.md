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


## How to Use StudyPocket ThoughtCitadel

**StudyPocket ThoughtCitadel** works **100% offline** across four connected tabs—no internet, accounts, or ads required.

### 1. Timer Tab (Distraction-Free Focus)
- **Subject Selector & `+ Add`:** Choose a built-in or custom subject from the dropdown (or tap **`+ Add`** to create a new subject that syncs across the entire app).
- **Duration Presets (`15m`, `25m`, `45m`, `60m`):** Pick your session length in minutes.
- **Countdown Ring (`Start` / `Reset`):** Tap **`Start`** to begin your focus session. Completing a session automatically logs those minutes to your **Progress** stats; tapping **`Reset`** returns the clock without logging an incomplete session.
- **Keep Screen Awake Switch:** Toggle **ON** to prevent your screen from dimming or locking while studying.

### 2. Plan Tab (Daily Command Center)
- **Upcoming Exam or Goal (`Set Target`):** Set your target exam title and date to display a live countdown at the top of your planner.
- **Flashcards Due Today (`Review`):** Shows how many spaced-repetition cards are due today—tap **`Review`** to jump straight into **My Notes** in **Flashcard Flip** mode with only today's due cards loaded.
- **Today's Study Checklist:** Type any study task or chapter you want to cover today, tap **`Add`**, and check items off as you finish them.

### 3. My Notes Tab (Notes & Spaced-Repetition Flashcards)
- **`New Note / Card`:** Create a note or Q&A flashcard under any subject. Tap any saved card anytime to edit its question, answer, or subject without losing its review progress.
- **Instant Search & Filter Chips:** Search across all subjects, questions, and answers in real time, or filter by **`All`**, **`Due Today`**, or any specific subject chip.
- **`Notes List` vs. `Flashcard Flip`:** Read and manage notes in **`Notes List`**, or switch to **`Flashcard Flip`** to tap cards to flip them and rate your recall with **`Again`** (review today), **`Good`** (+2 days), or **`Mastered`** (+7 days).

### 4. Progress Tab (Stats & Offline Backups)
- **Student Profile (`Edit`):** Customize your display name and personal study motto.
- **Streak, All-Time Focus & Daily Goal:** Track consecutive study days, cumulative focus minutes, and today's progress toward your daily goal (editable from 5 to 720 minutes).
- **Offline Data Backup (`Export Backup (.json)` / `Import Backup`):** Export all notes, flashcards (including review dates), tasks, goals, subjects, and study sessions into a local `.json` file—and restore it anytime if you reinstall the app or switch phones.
- **Subject Breakdown:** Automatically displays how many focus minutes you have logged per subject once you complete your first session.
