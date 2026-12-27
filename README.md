<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/e63722c3-78a7-4f88-8b7c-c8bb6ddb5498" />

**Morphs FileTime** is a lightweight, offline-first Android batch timestamp studio inspired by NewFileTime. Stamp selective directories, documents, images, and folders to one unified `DD/MM/YYYY HH:MM` timestamp—or shift existing timestamps older/younger—via Termux with a fast Python 3 engine, bottom-up folder stamping, and a pinned green apt-style progress bar
**Take full control of your file and folder timestamps on Android.**

Inspired by the classic Windows *NewFileTime* workflow, **Morphs FileTime** lets you batch-update **Modified (`mtime`)** and **Accessed (`atime`)** timestamps across selective Android directories without clutter or bloat. Whether you are unifying project folders before backing up, organizing media, or fixing timezone drift, Morphs FileTime generates clean, collision-safe Termux commands and `.sh` scripts in seconds.

#### Key Features
* **3 Precision Operation Modes:**
  * **Set Exact Time (`DD/MM/YYYY` + `HH:MM`):** Stamp all matched items to one unified date and time (24-hour, no seconds clutter), with 1-tap presets for **Now**, **Top of Hour (`:00`)**, and **Midnight (`00:00`)**.
  * **Shift Time (`+/-`):** Make timestamps older or younger by **Years, Months, Days, Hours, and Minutes** while preserving calendar month-end boundaries.
  * **Dry-Run Plan:** Preview exact matched file/folder counts and sample `Old -> New` timestamps before modifying anything on disk.
* **Selective Directories, Scope & File-Type Filters:**
  * **Quick Path Chips:** Jump straight to `Download`, `Documents`, `DCIM/Camera`, `Pictures`, `WhatsApp`, or any `Custom` path, with automatic space-quoting and custom folder exclusions (`.git`, `node_modules`, `.thumbnails`).
  * **3-Way Target Scope:** Choose **Files Only**, **Folders Only**, or **Files & Folders (Bottom-Up)**—processing files first and folders deepest-first so parent folder timestamps stay exact.
  * **File Type Filtering:** Target **All Regular Files**, **Documents**, **Images**, **Media (Images + Videos)**, **Other (Non-Document / Non-Image)**, or **Custom Extensions**.
* **Fast Termux Engine & Safety Guards:**
  * **Built-In First-Time Setup Guide:** One-tap copy commands for `termux-setup-storage` and `pkg install python -y`, plus a direct link to the official Termux GitHub releases.
  * **Pinned Green Progress Bar:** Uses Python 3 `os.utime()` with an apt-style bottom progress bar, `CTRL+C` safe interrupt handling, and optional `termux-media-scan` refresh.
  * **Bash Fallback & `.sh` Export:** Includes a zero-dependency Bash fallback and 1-tap `.sh` script download.
  * **System Path Safety Guard:** Automatically blocks accidental runs inside `/system`, `/vendor`, `/product`, `/data/data`, or `/Android/data`.
* **100% Free & Customizable:**
  * All **10 Themes + Live-Drag #11 Theme Mixer** unlocked out of the box, with Small/Medium/Large font scaling, a 52px Notch Safe-Zone buffer, Fullscreen mode, and instant in-RAM factory reset.
