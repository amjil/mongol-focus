# Minii Focus (Mongol Focus)

**Minii Focus** is a modern, cross-platform productivity, task management, and traditional lunar calendar application built specifically for **Traditional Vertical Mongolian Script (ᠮᠤᠩᠭᠤᠯ ᠪᠢᠴᠢᠭ)**. Inspired by clean, Things-style task workflows and traditional Mongolian cultural almanacs, it is built with **ClojureDart**, **Flutter**, and **Drift (SQLite)**.

---

## ✨ Key Features

### 1. Vertical Traditional Mongolian Task Management
* **Native Vertical Typography**: Designed from the ground up for left-to-right vertical Mongolian script (`OyunQaganTig` font) using the `mongol` Flutter package. Multiple alternative Oyun fonts are bundled for user selection.
* **Built-in Mongolian Virtual Keyboard**: Seamless vertical text input with candidate word prediction (FST-based dictionary), automatic punctuation mapping, and floating action toolbars.
* **Hierarchical Organization**:
  * **Categories & Lists**: Custom categories with icon pickers, drag-and-drop ordering, and a dedicated category management page.
  * **Subtasks & Checklists**: Break complex tasks down into manageable subtasks with real-time completion progress indicators.
  * **Recurrence & Reminders**: Configure no recurrence, daily, weekly, or monthly repeating tasks and exact local push notifications.
  * **Today & Logbook**: The *Today* view shows the current day's tasks, while the *Logbook* automatically archives completed tasks for historical review and statistics.
* **Search & Filtering**: Keyword search across tasks, with filters by category and due date.
* **Notes & Feedback**: Attach free-form notes to tasks, and send feedback to the developer directly from the Settings page.

### 2. Mongolian Lunar Calendar & Almanac (`ᠮᠤᠩᠭᠤᠯ ᠬᠤᠸᠠᠩᠯᠢ`)
* **Elder-Friendly High-Contrast UI**: Enlarged vertical typography, clear weekend tinting, and elevated Bento-style cards tailored for effortless readability across all age groups.
* **Smooth Horizontal Month Navigation**: Switch months naturally via horizontal swipe/drag gestures or the floating vertical month capsule, complete with synchronized slide-and-fade transitions.
* **Traditional Mongolian Lunar Almanac**:
  * Displays Lunar Month and Day names, Year Color & Element (`Жишээ: Хөхөгчин могой жил`), and Day Ganzhi (`Өдрийн өнгө`).
  * Highlights 24 Solar Terms (`24 улирал`) directly in the calendar grid and detail cards.
  * Shows the day's tasks in the bottom panel alongside almanac information.

### 3. Dual-Calendar Birthdays & Anniversaries (`ᠲᠦᠷᠦᠭᠰᠡᠨ ᠡᠳᠦᠷ ᠪᠠ ᠣᠢ`)
* **Solar & Lunar Support**: Record birthdays and memorials using either the **Lunar Calendar (`ᠪᠢᠯᠢᠭ᠎ᠦᠨ ᠤᠯᠠᠷᠢᠯ`)** or the **Gregorian Solar Calendar (`ᠠᠷᠭ᠎ᠠ᠎ᠶᠢᠨ ᠤᠯᠠᠷᠢᠯ`)**.
* **Smart Date Resolution**: Automatically handles Lunar leap months (`Илүү сар`), 30-to-29 small-month fallbacks, and Gregorian Feb 29 leap-year adjustments.
* **Standalone Countdown Page**: View all upcoming birthdays, memorials, and traditional festivals sorted by days remaining, with titled vertical number wheels (`ᠰᠠᠷ᠎ᠠ` / `ᠡᠳᠦᠷ`) for easy creation and editing.
* **Built-in Traditional Festivals**: One-tap toggle to display traditional Mongolian festivals (such as *Tsagaan Sar* `ᠴᠠᠭᠠᠨ ᠰᠠᠷ᠎ᠠ`, *Gal Tahih* `ᠭᠠᠯ ᠲᠠᠬᠢᠬᠤ ᠡᠳᠦᠷ`, etc.).
* **Automated Local Notifications**: Schedules local reminders at 09:00 AM both in advance (e.g., 3 days prior) and on the exact day of the anniversary.

### 4. Navigation
* **Bottom Navigation Bar**: Quick access to *Calendar*, *Anniversaries*, *Today*, *Logbook*, and *Settings*.
* **Sidebar Drawer**: Secondary navigation to *Today* and *Logbook*.

### 5. Settings, Updates & Theming
* **Preferences**: Theme and display preferences, managed on the Settings page.
* **In-App Update Check**: Checks for new versions against the configured stats server at a configurable interval (default: every 3 days).
* **Adaptive Material 3 Theming**: Full support for Light and Dark modes using dynamic Material 3 `ColorScheme` palettes.

---

## 🏗️ Project Structure

```text
.
├── assets/                     # App icons, Oyun fonts, IME dictionaries (fst/), next.zip, and .env config
├── android/ ios/ macos/        # Platform runner projects
├── linux/ windows/ web/        # Platform runner projects (web/ includes OyunQaganTig font, privacy_policy.html)
├── lib/                        # Dart interop & Drift SQLite layer
│   ├── cljd-out/               # ClojureDart compiler output (generated, do not edit by hand)
│   ├── connection/             # Native / Web / unsupported SQLite connections
│   ├── database.dart           # Drift table definitions (Tasks, Categories, Anniversaries)
│   ├── database.g.dart         # Generated Drift query & data classes
│   ├── notification_helper.dart# Platform-specific notification permission helpers
│   ├── post_frame_trigger.dart # Post-frame callback helper
│   └── main.dart               # Flutter entry point bridging to ClojureDart
├── src/minii_focus/            # ClojureDart application source
│   ├── logic/                  # Pure business logic & reactive DB streams
│   │   ├── anniversary.cljd    # Solar/Lunar date resolution & countdown engine
│   │   ├── category_actions.cljd
│   │   ├── db.cljd             # Reactive Drift streams & CRUD operations
│   │   ├── env.cljd            # Reads configuration from assets/.env
│   │   ├── feedback.cljd       # Feedback submission to the stats server
│   │   ├── lunar.cljd          # Mongolian lunar calendar calculations
│   │   ├── notification.cljd   # Local push notification scheduling
│   │   ├── records.cljd        # Drift row <-> Clojure map normalization
│   │   ├── search_actions.cljd # Search dialog & search logic
│   │   ├── stats.cljd          # Task completion statistics
│   │   ├── stream_util.cljd    # Stream helpers for DB query results
│   │   ├── task.cljd           # Task grouping and filtering helpers
│   │   ├── task_actions.cljd   # Task create / edit / complete actions
│   │   └── update.cljd         # In-app version update check
│   ├── pages/                  # Top-level application screens
│   │   ├── anniversary_management.cljd # Standalone Birthday & Anniversary page
│   │   ├── calendar_page.cljd          # Mongolian Lunar Calendar page
│   │   ├── category_management.cljd    # Category CRUD & reordering page
│   │   ├── home.cljd                   # Main task list & navigation shell
│   │   ├── settings.cljd               # Theme, feedback & update page
│   │   ├── subtasks_list.cljd          # Subtasks management view
│   │   └── task_detail.cljd            # Detailed task editor
│   ├── state/
│   │   └── store.cljd          # Global UI state atoms
│   ├── widgets/                # Reusable vertical Mongolian UI components
│   │   ├── calendar/           # Modularized calendar sub-components
│   │   │   ├── body.cljd       # Top grid + bottom Bento split layout
│   │   │   ├── dates.cljd      # Grid cell date helpers
│   │   │   ├── dialogs.cljd    # Elder-friendly large-font modals & wheel pickers
│   │   │   ├── grid.cljd       # Month switcher pill & 7x6 day cells
│   │   │   ├── panels.cljd     # Bottom lunar almanac & day tasks cards
│   │   │   ├── state.cljd      # Calendar month, selected date & swipe state
│   │   │   └── theme.cljd      # Calendar typography & Material 3 palette
│   │   ├── action_toolbar.cljd # Floating action toolbar above the keyboard
│   │   ├── app_drawer.cljd     # Sidebar drawer container
│   │   ├── bottom_nav.cljd     # Main bottom navigation bar
│   │   ├── category.cljd       # Category chips & selection dialog
│   │   ├── category_form_dialog.cljd
│   │   ├── confirm_dialog.cljd
│   │   ├── fab.cljd            # Floating action button
│   │   ├── feedback_dialog.cljd# Feedback input dialog (with Mongolian keyboard)
│   │   ├── input_dialog.cljd   # Unified Mongolian virtual keyboard input dialog
│   │   ├── main_list.cljd      # Today / Logbook task list
│   │   ├── search_button.cljd  # Search button with filter-state indicator
│   │   ├── section_header.cljd # Vertical group title component
│   │   ├── sidebar.cljd        # Sidebar navigation items
│   │   └── task_card.cljd      # Task card with completion & reminder actions
│   ├── main.cljd               # ClojureDart app initialization (loads .env)
│   ├── route_names.cljd        # Named route constants
│   └── routes.cljd             # Route table configuration
├── test/                       # Flutter tests
├── tools/                      # Helper scripts (app/package name, version bump, icon generation)
├── deps.edn                    # ClojureDart dependencies & aliases
└── pubspec.yaml                # Flutter/Dart package dependencies
```

---

## 🚀 Getting Started

### Prerequisites
* **Flutter SDK** (3.x or later; Dart SDK `^3.10.4`)
* **Clojure CLI** (`clj` / `clojure`)
* **Java JDK** (11 or later, required by Clojure CLI)
* **Sibling repositories** — `deps.edn` references the following local projects, so they must be cloned next to this one (in the same parent directory):
  * `../mongol-virtual-keyboard`
  * `../mongol-date-picker`
  * `../mgl-components`
  * `../mgl-ime-core`

  ```text
  projects/
  ├── mongol-focus/
  ├── mongol-virtual-keyboard/
  ├── mongol-date-picker/
  ├── mgl-components/
  └── mgl-ime-core/
  ```

### 1. Configure the Environment
The app loads `assets/.env` at startup (via `flutter_dotenv`). Create or update this file with the following keys:

| Key | Used by | Description |
| --- | --- | --- |
| `stats_server_url` | feedback, stats, update check | Base URL of the stats / feedback server |
| `stats_app_id` | feedback, stats, update check | Application identifier on the stats server |
| `stats_basic_auth_user` | stats server requests | Basic-auth username |
| `stats_basic_auth_pass` | stats server requests | Basic-auth password |
| `update_check_interval_days` | update check | How often to check for updates, in days (default `3`) |

> ⚠️ `assets/.env` is bundled into the app as an asset. Do **not** commit real credentials to a public repository; use placeholder values in shared copies.

### 2. Install Dependencies
Fetch the Dart/Flutter packages:
```bash
flutter pub get
```

### 3. Generate Drift Database Code (If Schema Changed)
If you modify `lib/database.dart`, regenerate `lib/database.g.dart` using `build_runner`:
```bash
dart run build_runner build --delete-conflicting-outputs
```

### 4. Run the Application with ClojureDart
Start the ClojureDart compiler and launch the Flutter app on your connected device or simulator:
```bash
clj -M:cljd flutter
```
*(Or pass a target device, e.g., `clj -M:cljd flutter -d macos`, `-d chrome`, or `-d <device-id>`).*

> The ClojureDart compiler writes generated Dart code to `lib/cljd-out/`. Edit the `.cljd` sources in `src/` instead of the generated files.

---

## 🛠️ Tech Stack

* **Language**: [ClojureDart](https://github.com/Tensegritics/ClojureDart)
* **UI Framework**: [Flutter](https://flutter.dev/) (Material 3)
* **Vertical Script Layout**: [`mongol`](https://pub.dev/packages/mongol) & [`mongol_code`](https://pub.dev/packages/mongol_code)
* **Mongolian Input**: `mongol-virtual-keyboard` & `mgl-ime-core` (FST dictionary, candidate prediction)
* **Mongolian Date Picker**: `mongol-date-picker` (local package)
* **Local Database**: [Drift](https://drift.simonbinder.eu/) (Reactive SQLite) with `sqlite3_flutter_libs`
* **Lunar & Solar Astronomy**: [`lunar`](https://pub.dev/packages/lunar)
* **Local Notifications**: [`flutter_local_notifications`](https://pub.dev/packages/flutter_local_notifications) & [`timezone`](https://pub.dev/packages/timezone) & [`flutter_timezone`](https://pub.dev/packages/flutter_timezone)
* **Networking & Config**: [`http`](https://pub.dev/packages/http) (feedback / stats / update check) & [`flutter_dotenv`](https://pub.dev/packages/flutter_dotenv)
* **Storage & Platform Utilities**: [`shared_preferences`](https://pub.dev/packages/shared_preferences), [`path_provider`](https://pub.dev/packages/path_provider), [`package_info_plus`](https://pub.dev/packages/package_info_plus), [`url_launcher`](https://pub.dev/packages/url_launcher), [`vibration`](https://pub.dev/packages/vibration)
* **UI Helpers**: [`flutter_slidable`](https://pub.dev/packages/flutter_slidable), [`flutter_styled_toast`](https://pub.dev/packages/flutter_styled_toast)

---

## 📄 License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.
