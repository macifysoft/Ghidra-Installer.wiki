# Ghidra Installer

**Ghidra Installer** is a free, open-source installer for [Ghidra](https://github.com/NationalSecurityAgency/ghidra), the NSA's software reverse-engineering suite, on **macOS** and **Windows**.

Pick a Ghidra release and the installer downloads it, verifies it, sets up the right version of Java and installs Ghidra ready to run. You don't need to find a JDK, set `JAVA_HOME` or edit any scripts yourself.

| macOS | Windows |
|---|---|
| ![Ghidra Installer on macOS](https://github.com/macifysoft/Ghidra-Installer/blob/main/screenshots/macos.jpg?raw=true) | ![Ghidra Installer on Windows](https://github.com/macifysoft/Ghidra-Installer/blob/main/screenshots/windows-2.jpg?raw=true) |

## What it does

- **Any recent Ghidra release:** lists the 10 most recent releases from the official Ghidra GitHub repository and shows each one's release date, size and SHA-256.
- **Verified downloads:** every Ghidra and Java download is checked against its published SHA-256 before anything is installed.
- **Automatic Java:** asks Ghidra itself which Java version it needs, then uses a suitable JDK you already have or installs [Eclipse Temurin](https://adoptium.net/).
- **Side-by-side versions:** install several Ghidra versions at once and manage them from inside the installer.
- **Clean removal:** removes the app or folder, its shortcuts and the installer's own tracking data.

### macOS
- Installs each version as a normal Mac app in `/Applications`, e.g. `Ghidra 12.2.app`
- Builds Ghidra's macOS native components (decompiler, Sleigh) automatically when a release doesn't include them
- Light and Dark mode
- Self-contained Apple Silicon app: no Python, Java or other setup needed to run it

### Windows
- Desktop and Start Menu shortcuts (both optional)
- Java installed through **winget**, or downloaded directly from Adoptium
- **Repair Shortcuts** and fast uninstall from the Manage window
- No administrator rights needed: installs to your user profile

## Quick start

1. Download the zip for your platform from the [latest release](https://github.com/macifysoft/Ghidra-Installer/releases/latest).
2. Unzip it and open the installer. See [Installation](Installation) for first-launch security prompts.
3. Choose a Ghidra version and click **Download & Install**.

## Wiki pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Downloading, first launch, Gatekeeper and SmartScreen |
| [Using the Installer](Using-the-Installer) | A walk through the window and each install step |
| [Java Setup](Java-Setup) | How the right Java version is detected, found and installed |
| [Managing Installations](Managing-Installations) | Multiple versions, reinstalling, repairing and removing |
| [File Locations](File-Locations) | Where everything is installed on each platform |
| [Building from Source](Building-from-Source) | Running the scripts directly and building the apps |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [FAQ](FAQ) | Short answers to common questions |

## Disclaimer

Ghidra Installer is an independent community project by [Macify Software](https://macify.co.uk). It is **not affiliated with or endorsed by the NSA** or the Ghidra team. Ghidra and Java are always downloaded from their official sources (GitHub and Adoptium) and are not modified.
