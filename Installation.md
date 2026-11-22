# Installation

## Download

Get the latest release from the [Releases page](https://github.com/macifysoft/Ghidra-Installer/releases/latest):

| Platform | Download | Requirements |
|---|---|---|
| macOS | `GhidraInstaller_MacOS.zip` | Apple Silicon Mac (M1 or later) |
| Windows | `GhidraInstaller_Windows.zip` | Windows 10 or 11 |

Each asset's SHA-256 is shown on the release page if you want to check your download.

You also need:

- **An internet connection** to download Ghidra (about 550 MB) and, if needed, Java (about 200 MB)
- **About 2 GB of free disk space** for Ghidra, Java and the temporary files used during install

---

## macOS

1. Double-click `GhidraInstaller_MacOS.zip` to unzip it.
2. Optionally, move **GhidraInstaller.app** to your Applications folder.
3. **First launch only:** the app is ad-hoc signed but not notarised by Apple, so macOS blocks a normal double-click the first time. To open it:
   - **Right-click** (or Control-click) **GhidraInstaller.app**, choose **Open**, then click **Open** in the dialog.
   - Or double-click it, dismiss the warning, then go to **System Settings › Privacy & Security** and click **Open Anyway**.

After the first launch it opens normally.

> The app bundles its own Python, Tcl/Tk and certificate store, so nothing else needs installing on the Mac to run it.

### What the installer may ask for on macOS

- **Xcode Command Line Tools:** if they aren't installed, the installer offers to install them and opens Apple's installer. They're needed to compile Ghidra's native components. The installer waits up to 20 minutes for that install to finish.
- **Rosetta 2:** on Apple Silicon, Rosetta 2 is installed silently if it isn't already present.

---

## Windows

1. Right-click `GhidraInstaller_Windows.zip` and choose **Extract All…**
2. Open the extracted folder and run the installer.
3. **If Microsoft Defender SmartScreen appears** ("Windows protected your PC"), click **More info › Run anyway**. This happens because the installer isn't code-signed with a paid certificate.

No administrator rights are needed: Ghidra installs into your user profile (`%LOCALAPPDATA%\Ghidra`). See [File Locations](File-Locations).

### Java on Windows

If a suitable Java isn't found, the installer installs Eclipse Temurin using **winget** (part of the App Installer from the Microsoft Store, included with Windows 11). If winget isn't available, it downloads Temurin directly from Adoptium instead. See [Java Setup](Java-Setup).

---

Next: [Using the Installer](Using-the-Installer)
