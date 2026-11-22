# Using the Installer

## The main window

| Field | Meaning |
|---|---|
| **Version** | Ghidra release to install. Lists the 10 most recent releases from the official repository, newest first. |
| **Installed** | Whether this version is already installed (and where). |
| **Released** | The release date on GitHub. |
| **Download size** | Size of the Ghidra zip. |
| **SHA-256** | Checksum published with the release. The download is verified against it, and the field shows **✓ verified** once it matches. |
| **Java** | Whether a suitable Java is already on your machine. If not, it says Java will be installed automatically. |
| **Native build** *(macOS)* | Whether this release includes macOS native components, or whether they'll be compiled during install. |

Below that are:

- **Install Location:** where Ghidra is installed.
  - macOS defaults to `/Applications`. Click **Choose…** to change it.
  - Windows defaults to `%LOCALAPPDATA%\Ghidra`. Click **Browse…** to change it.
- **Shortcut options** *(Windows)*: **Create Desktop shortcut** and **Add to Start Menu**.
- **Progress:** the current step, a progress bar and details such as download speed and time remaining.
- **Activity:** a full log of everything the installer does. On short screens, the macOS version shows it in a column on the right.

## Installing

Choose a version and click **Download & Install**. You can click **Cancel** at any time.

### macOS steps

| Step | What happens |
|---|---|
| **Pre-flight** | Checks for Xcode Command Line Tools and, on Apple Silicon, Rosetta 2. Installs them if missing. |
| **1 · Download** | Downloads the Ghidra zip from the official GitHub release and verifies its SHA-256. A mismatch stops the install. |
| **2 · Extract** | Extracts with `bsdtar`, which keeps the native binaries executable. |
| **3 · Java** | Detects which Java the release needs, then uses an existing JDK or downloads Temurin. See [Java Setup](Java-Setup). |
| **4 · Build app** | Creates `Ghidra <version>.app`. If needed, it compiles the macOS native components (decompiler, Sleigh) from source, which takes about 5–10 minutes. The finished app is moved to the install location with the Gatekeeper quarantine flag removed. |

### Windows steps

| Step | What happens |
|---|---|
| **1 · Download** | Downloads the Ghidra zip from the official GitHub release and verifies its SHA-256. A mismatch stops the install. |
| **2 · Extract & Java** | Extracts Ghidra, detects the Java version it needs, then uses an existing JDK or installs Temurin (winget first, then a direct download). |
| **3 · Install** | Moves Ghidra into place and creates a launcher (`launch_ghidra.bat` / `.vbs`) that points Ghidra at the right Java. Then adds the shortcuts you selected. |

## Launching Ghidra

- **macOS:** open **Ghidra 12.2** (or whichever version) from Applications, Launchpad or Spotlight. Each version is a separate app, so several can sit side by side.
- **Windows:** use the **Ghidra 12.2** shortcut on the Desktop or in the Start Menu. The shortcut runs `launch_ghidra.vbs`, which starts Ghidra with the right Java and no console window.

## Quitting

**Quit**, the window's close button, **⌘Q** / **⌘W** and **Dock › Quit** on macOS all close the installer straight away. If an install is in progress, you're asked first, and anything still running (downloads, extraction, the native build) is stopped.

---

Next: [Java Setup](Java-Setup)
