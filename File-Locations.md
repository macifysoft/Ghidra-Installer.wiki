# File Locations

## macOS

| What | Location |
|---|---|
| Ghidra apps | `/Applications/Ghidra <version>.app` (or the folder you chose) |
| Ghidra files inside the app | `Ghidra <version>.app/Contents/Resources/ghidra/` |
| Java installed by the installer | `~/Library/Java/JavaVirtualMachines/<temurin>.jdk` |
| Installer tracking data | `~/Library/Application Support/GhidraInstaller/install_info.json` |
| Temporary download/build folder | `$TMPDIR/GhidraInstall_*` (removed after install) |
| Ghidra user settings (created by Ghidra) | `~/Library/ghidra/` |

**Removing Java manually:**

```
rm -rf ~/Library/Java/JavaVirtualMachines/<temurin-folder>.jdk
```

Run `/usr/libexec/java_home -V` to list installed JDKs and their paths.

## Windows

| What | Location |
|---|---|
| Ghidra versions | `%LOCALAPPDATA%\Ghidra\ghidra_<version>_PUBLIC\` (or the folder you chose) |
| Launcher | `launch_ghidra.bat` and `launch_ghidra.vbs` inside each version folder |
| Java (direct download) | `%LOCALAPPDATA%\GhidraInstaller\jdk\` |
| Java (winget) | Usually `C:\Program Files\Eclipse Adoptium\jdk-<version>\` |
| Installer tracking data | `%APPDATA%\GhidraInstaller\install_info.json` |
| Desktop shortcut | `Desktop\Ghidra <version>.lnk` |
| Start Menu shortcut | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\` |
| Ghidra user settings (created by Ghidra) | `%APPDATA%\ghidra\` |

`%LOCALAPPDATA%` is normally `C:\Users\<you>\AppData\Local` and `%APPDATA%` is `C:\Users\<you>\AppData\Roaming`. Paste either into the File Explorer address bar to open it.

**Removing Java manually:**

- If installed by winget:
  ```
  winget uninstall EclipseAdoptium.Temurin.25.JDK
  ```
  Change `25` to the version you have.
- If downloaded directly: delete `%LOCALAPPDATA%\GhidraInstaller\jdk`.

---

Next: [Building from Source](Building-from-Source)
