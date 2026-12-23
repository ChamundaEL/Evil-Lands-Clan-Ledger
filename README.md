# EL Clan Ledger

**EL Clan Ledger** is a **100% offline** Android roster, raid, and weekly bounty manager built for RPG clan leaders. It stores everything locally on your device in SQLite, has **zero internet permissions**, and requires **no account, no login, and no cloud sync**.

> **Built by [चामुण्डा](https://github.com/ChamundaEL/Evil-Lands-Clan-Ledger/commits?author=ChamundaEL)** · Version `1.3` · Android `7.0+` (`minSdk 24`)

---

## Screenshots

| Home | Overlay & OCR | Quick Add |
| :---: | :---: | :---: |
| ![Home](./Home.jpg) | ![OCR](./OCR.jpg) | ![Quick Add](./Quick%20Add.jpg) |

| Settings | Backup Files | Clan Icons |
| :---: | :---: | :---: |
| ![Settings](./Settings.jpg) | ![Backup Files](./Backup%20Files.jpg) | ![Clan Icons](./Clan%20Icons.jpg) |

---

## ✨ Key Features

### 1. 5 Color-Coded Roster Tables & Smart 8-Char Tag IDs
- Manage players across **5 dedicated tables**: **Clan**, **Other Clan**, **Removed**, **Blacklisted**, and **Left**.
- Every record is indexed by its unique **8-character alphanumeric Tag ID** (symbols auto-stripped, uppercase normalized).
- **Live duplicate detection** warns immediately if a Tag ID already exists in *any* table—highlighting Blacklisted/Removed matches in red.
- **Realm Search** searches across all 5 tables at once (by Tag ID, name, Discord ID, clan, reason, tags, map, or notes) and jumps straight to the record.
- **Tenure tracking:** Automatically freezes tenure days when a player leaves/is removed and resumes from their original join date if they rejoin.
- **Medals & Custom Tags:** Assign up to 2 medals per Clan member, create custom tags, and mark tags as required for audits.

### 2. Floating In-Game Overlay (Translucent & 0-RAM on Close)
- Launch a movable, translucent **Quick Add** bubble on top of any app or game without switching out.
- Adjust opacity (`%`) to keep your game visible behind the panel, and drag the top bar anywhere.
- Tap **`⇄ VIEW`** to browse any color-coded table, tap a member to edit **Weekly Bounty Points** (pinned at top), **Tag chips**, or **Shift Table** right inside the overlay.
- **Visual save cues:** Amber `●` for unsaved edits, green `✓` when saved.
- Respects your **per-table hidden field settings** automatically.
- **Zero background RAM when closed:** Tapping **`×`** stops the overlay service completely and shrinks local database memory.

### 3. One-Shot On-Device Screen OCR
- Tap **`SNIP`** inside the overlay to grab a **single** screen frame and extract an **8-character Tag ID** offline on your device.
- **Lock Tag Area:** Drag and adjust a selection box once, lock it, and future snips grab the Tag ID from that spot instantly.
- Immediately discards and recycles the screen frame and closes the recognizer & OCR service after reading. Nothing ever leaves your device.

### 4. Weekly Bounty Board & Multi-Week Trends
- Dedicated **Weekly Bounty Leaderboard** ranking all Clan members for any Sunday-ending week.
- Fast inline logging with **`+50` / `+100` / `+250`** bump buttons or direct score input dialog.
- Summary KPI strip (**Week Total**, **Submitted**, **Pending**).
- **Multi-week trends:** Compares each player against last week (`↑` / `↓` delta and previous week score) and highlights members at **0 points for 2+ consecutive weeks** (respecting each player's join date so new recruits aren't falsely flagged).
- Sort by **Highest**, **Pending First**, **Zero 2w+**, or **Name A–Z**.
- Individual Clan member detail screens also include a **monthly bounty line graph**.

### 5. Bulk Actions & Quick Undo
- **View Records (Codex) Multi-Select:** Toggle the checklist icon to select multiple players and perform **Bulk `+ Tag`**, **Bulk `- Tag`**, or **Bulk Shift Table** (with a shared reason prompt when moving to Removed/Blacklisted, respecting per-table Reason settings).
- **Under Check Audit:** Automatically lists `Under Check` members missing required tags, with checklist **Bulk `+ Add Tag`** support.
- **Snackbar Undo:** Deleting a member, shifting a member, or bulk shifting shows an immediate **UNDO** button on the bottom bar that restores exact record data and table state.

### 6. Monster Hunt Planner, Dual Alarms & Reboot Restore
- Visual calendar planner with hunt date, start/end time, map, server, notes, and squad party selection.
- **Session Start & End Alarms:** Integrated directly into each hunt session (Start alarm with `0–30m` lead time + optional End alarm).
- **Independent Hunt Alarms:** Separate standalone alarms (with optional Daily Repeat) for quick daily reminders.
- **Custom Alarm Audio:** Use the system default alarm, the bundled *Heroic Welcome* anthem, or import your own audio file. Notifications include **Snooze 5m** and **Dismiss**.
- **Auto-restore after reboot:** Automatically reschedules active session and independent alarms after phone restarts or time/timezone changes.
- **Alarm Readiness Check & Test Alarm:** Displays live status for **Exact Alarms** and **Battery Optimization** with one-tap links to Android settings, plus a **Test 5s** alarm button.

### 7. One-Tap Discord / WhatsApp Text Summaries
Offline **Copy** and **Share** (`Intent.ACTION_SEND`) buttons generate clean, formatted text summaries for:
- **Monster Hunt Lineups** (title, date, start/end time, map, server, squad list, notes)
- **Weekly Bounty Leaderboard** (submitted count, total pts, ranked scores, pending list)
- **Under Check Missing-Tag Report**
- **Map Distribution Roster** (Map 1 – Map 13 breakdown)

### 8. Map Distribution, 10-Day Stats & Activity Logs
- **Map Distribution:** Stacked horizontal role bars across **Map 1 – Map 13** showing Leaders/Co-Leaders, Elders, Members, and Under Check counts, expandable to view each member.
- **Activity Logs:** Searchable, filterable audit trail with field-level diffs (`ADD`, `EDIT`, `DELETE`, `SHIFT`, `IMPORT`, etc.) and one-tap **Trim Old Logs (`Keep 30d` / `Keep 90d`)**.
- **10-Day Snapshot Chart:** Visual roster count trend over the last 10 days.

### 9. Home Screen Widget, Customization & Offline PIN Lock
- **Compact Home Screen Widget:** Static zero-RAM `RemoteViews` widget showing clan name, Clan member count, next upcoming Monster Hunt (date/time/map/server/alarm badge), **`OPEN APP`**, and **`OVERLAY`** shortcuts.
- **Table-Wise Field Customization:** In **Settings → Clan → Customize Tables & Fields**, toggle individual fields (and departure reasons) ON/OFF separately per table—hidden fields are omitted in both the app and the floating overlay.
- **Custom Clan Branding:** Custom clan name, tagline, region, color theme accents, preset crests, or cropped custom clan icon (zero-permission Android Photo Picker).
- **Optional Offline PIN Lock:** Local **4–6 digit PIN** (stored as salted SHA-256 hash) that locks the app on cold start and when returning from the background. Never exported in portable `.json` backups.
- **Built-in App Guide:** Easy, category-filtered in-app guide explaining every workflow step by step.

---

## 💾 Manual-Only Backups & Restore

**Android Auto Backup is completely disabled (`allowBackup="false"`)** so nothing ever leaves your phone automatically. You stay 100% in control:

- **Backup Everything (`.json`):** Saves **all** 5 roster tables, Weekly Bounty history, Monster Hunt sessions & alarms, activity logs, tags, medals, departure reasons, per-table field settings, theme, and alarm tone mode into **one single file** *(PIN lock is intentionally excluded)*.
- **Restore from File (`.json`):** Choose between:
  - **Merge** — keeps existing records and adds/updates from the backup.
  - **Clean Replace** — wipes current data and loads the backup fresh.
- **Backup Age Reminder:** Home screen shows a subtle reminder pill if you have records and have never backed up or haven't backed up in **7+ days**.
- **CSV Export & Import:** Export all rosters to `.csv` for Excel/Google Sheets, or **Import Rosters (CSV)** (requires a `TagID` column) to bring in existing spreadsheets.
- **Raw SQLite Export (`.db`):** Save a WAL-checkpointed copy of the local database.
- **Copy/Paste Settings Snippet:** Share just your clan settings, tags, medals, and theme without player data.

> ⚠️ **Important for GitHub APK Users:** Always save a **Backup Everything (`.json`)** file before reinstalling, switching phones, or if an app signature ever changes. Android only lets you install updates directly over an existing APK when signed with the same keystore.

---

## 🔒 Privacy, Permissions & Anti-Ban Transparency

EL Clan Ledger is designed to be completely isolated from games and the internet:

- **Explicitly Removed Permissions:**
  - `INTERNET` (`tools:node="remove"`)
  - `ACCESS_NETWORK_STATE` (`tools:node="remove"`)
- **No Cloud / No Tracking:** No accounts, no analytics, no ads, no crash-reporting SDKs, and Android Auto Backup disabled (`allowBackup="false"`).
- **No Game Data / Invasive APIs:** Zero usage of `AccessibilityService`, `USAGE_STATS`, `QUERY_ALL_PACKAGES`, `getInstalledPackages`, `getRunningAppProcesses`, `ptrace`, `Runtime.getRuntime`, or `ProcessBuilder`.
- **Permissions Used (Least Privilege):**
  - `SYSTEM_ALERT_WINDOW` — Optional floating Quick Add / View overlay window.
  - `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` — Keeps the user-opened floating overlay alive only until you tap `×`.
  - `FOREGROUND_SERVICE_MEDIA_PROJECTION` — One-shot screen frame capture strictly when you tap **SNIP** for offline OCR; discarded immediately.
  - `POST_NOTIFICATIONS` & `VIBRATE` — For Monster Hunt alarm alerts.
  - `SCHEDULE_EXACT_ALARM` — For accurate raid alarm timing.
  - `RECEIVE_BOOT_COMPLETED` — Reschedules active alarms after device restart or time/timezone change.

> *Transparency Note:* The floating overlay draws a separate Android window on top (like a chat bubble) and never modifies game files, memory, network traffic, or input. Because every game studio sets its own rules regarding overlays or screen capture, no third-party tool can legally guarantee studio policy—players who prefer not to use overlays/OCR can still use every roster, bounty, hunt, and alarm feature without granting those permissions.

---

## ⚡ Performance & Memory Design

- When closed or after tapping **`×`** on the overlay, `FloatingOverlayService` stops itself, recycles its icon bitmap, and trims both SQLite databases (`CitadelDatabase` & `LogsDatabase`).
- `MainActivity.onStop()` and `onTrimMemory()` automatically shrink SQLite memory when backgrounded.
- Alarms rely on Android's system `AlarmManager` and the widget uses static `RemoteViews` (**no idle background services**).
- OCR recycles full-screen & cropped bitmaps and closes its `ImageReader`, recognizer, and service immediately after each snip.
- Built-in **Trim Old Logs (`Keep 30d` / `Keep 90d`)** keeps storage lean long-term.

---

## 🛠️ Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose + Material Design 3
- **Database:** Room SQLite (WAL mode, separate databases for roster data and activity logs)
- **State & Navigation:** ViewModel, StateFlow / SharedFlow, Navigation Compose
- **On-Device OCR:** Google ML Kit Text Recognition *(offline model; requires user-initiated `MediaProjection`)*
- **Alarms & Widget:** Android `AlarmManager` + `BootAlarmReceiver`, `AppWidgetProvider` (`RemoteViews`)
- **Security:** Salted SHA-256 local PIN lock (`java.security.MessageDigest` + `SecureRandom`), Storage Access Framework (SAF) & Android Photo Picker

---

## Installation

1. Open the [Releases](https://github.com/ChamundaEL/Evil-Lands-Clan-Ledger/releases) page and download the latest APK (e.g., `v1.3`).
2. Install the APK on your Android device.
3. Only grant **Display over other apps** if you want to use the floating overlay widget.

---

## ⚠️ Disclaimer

EL Clan Ledger is an independent, unofficial offline roster tool for RPG clans and is not affiliated with, endorsed by, or sponsored by any game studio.
