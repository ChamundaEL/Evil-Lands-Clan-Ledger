# Evil-Lands-Clan-Ledger
Offline Android app for tracking and managing clan ledger entries.

**EL Clan Ledger** is a free, fan-made, 100% offline Android companion utility built for **Evil Lands** clan leaders to manage member rosters, Tag IDs, medals, hunt logs, and local alarms without switching apps or relying on cloud servers.

---

## Screenshots

| Home | Overlay & OCR | Quick Add |
| :---: | :---: | :---: |
| ![Home](./Home.jpg) | ![OCR](./OCR.jpg) | ![Quick Add](./Quick%20Add.jpg) |

| Settings | Backup Files | Clan Icons |
| :---: | :---: | :---: |
| ![Settings](./Settings.jpg) | ![Backup Files](./Backup%20Files.jpg) | ![Clan Icons](./Clan%20Icons.jpg) |

> Put these images in the same folder as `README.md` (or update the paths if they live in a `screenshots/` folder).

---

## Key Features

* **Floating Overlay Widget (`SYSTEM_ALERT_WINDOW`)**
  * Movable, opacity-adjustable overlay over the game so leaders can view, add, and edit records without leaving the match.
  * Includes an in-app **Visual Guide** walking through the overlay, roster, alarm, and data flow.
* **On-Device OCR & Clipboard**
  * Opt-in, offline text extraction (1-shot screen read or saved screenshot) aimed at capturing 8-character Tag IDs.
  * Images are discarded immediately—never saved to a gallery, recorded as video, or uploaded.
  * Tap extracted lines to copy to the clipboard or auto-fill fields.
* **Roster & Tag Management**
  * Organize records across **Clan**, **Other Clan**, **Removed**, **Blacklisted**, and **Left** tables with duplicate warnings and alert states.
  * Track medals, custom tags, roles, statuses, maps, Discord IDs, and **Under Check** requirements.
* **Hunts, Alarms & Shield Library**
  * Plan raid parties on a calendar, run standalone local reminders (such as a manual World Boss alarm), and customize crests from the built-in shield icon library.
* **100% Offline SQLite/WAL Storage & Backups**
  * Local SQLite/WAL database with audit logs and zero-cloud exports (**CSV**, **JSON** full backup/restore, and **`.db`** snapshots)[cite: 13, 14, 15, 16, 17, 18].

---

## Privacy & Game-Safety Architecture

* **Zero internet permission:** No accounts, no servers, no ads, and no telemetry/analytics.
* **No game interference:** Does **not** read game memory, modify game files, inject code, intercept network traffic, read live game timers, or automate gameplay.

---

## Installation

1. Open the [Releases](https://github.com/ChamundaEL/Evil-Lands-Clan-Ledger/releases) page and download the latest APK (e.g., `v1.1`).
2. Install the APK on your Android device.
3. Only grant **Display over other apps** if you want to use the floating overlay widget.

---

## Disclaimer

Unofficial, fan-made utility. Not affiliated with, endorsed by, or sponsored by Rage Quit Games or **Evil Lands**.
