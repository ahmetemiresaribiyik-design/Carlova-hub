# Introducing Carlova

Carlova is an independent operating system for 64-bit PCs. It is not a Linux distribution:
the kernel, window system and built-in apps are written in Rust for Carlova,
with open source libraries where they make sense.

## Highlights

- **Its own desktop.** Windows, a taskbar, a searchable app menu, and light, night and dark themes.
- **Built-in apps.** File Manager, Notepad, Paint, Calculator, Clock, Image Viewer, Sound Player, Terminal, Task Manager and Minesweeper.
- **Settings.** Themes, wallpaper, keyboard layout, notifications, sound, power and accessibility.
- **BetaCode.** A tabbed code editor that runs your scripts with F5.
- **Wandering Cat.** A tabbed web browser. Carlova 27 brings the Chromium engine, with JavaScript, modern websites and video.
- **Colmail.** A mail app for your existing IMAP and SMTP account.
- **Accounts.** Every account is password protected and its files are encrypted.
- **Runs Linux programs.** A compatibility layer runs unmodified Linux programs, including Python, Git, curl, GCC and GTK 3 apps.
- **Uses all processor cores.** Heavy work moves to the other cores, so the desktop stays responsive.
- **Make your own apps.** Write small windowed apps in Rhai, or native programs in Rust or C.

## Screenshots

The interface is currently in Turkish. English is planned.

| | |
|---|---|
| ![Files](screenshots/files.png) File Manager | ![BetaCode](screenshots/betacode.png) BetaCode |
| ![Night theme](screenshots/night-theme.png) Night theme | ![Wandering Cat](screenshots/wandering-cat.png) Wandering Cat |
| ![Paint](screenshots/paint.png) Paint | ![GCC in the terminal](screenshots/linux-gcc.png) GCC, a Linux program, in the Carlova terminal |
| ![Settings](screenshots/settings.png) Settings | |

## What to expect today

- Carlova is developed and tested in the QEMU emulator. Version 0.5.16 has been tested on a ThinkPad E495: startup, input devices, sound, battery, the desktop and accounts work.
- It starts from a USB drive. It does not install to, or write to, the internal disk. It reads the disk's name and partition table to list them, and has no code that writes to it.
- Wi-Fi does not work yet. The driver is in development.
- The system is in early development. It should not be used for important files.

## Roadmap

| Step | State |
|---|---|
| Desktop, built-in apps, saving to USB | Works in QEMU |
| Networking, HTTPS, mail | Works in QEMU |
| Linux programs: Python, Git, GCC, GTK 3 | Works in QEMU |
| Updates and app store through this repository | In progress |
| Multi-core support | Works in QEMU |
| Firefox | Pages and sound work in QEMU, not published yet |
| Chromium as the engine of Wandering Cat | Works in QEMU, not published yet |
| Installing to an internal NVMe or SATA disk | In progress: disks can be listed (read-only) |
| Wi-Fi | In development, does not work yet |
| Graphics card driver | Planned |
| DoReMi, Carlova's own programming language | Planned |
| **Carlova 27**, the first public release | Planned for 2027 |
