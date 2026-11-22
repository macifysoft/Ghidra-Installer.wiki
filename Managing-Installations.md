# Managing Installations

The installer keeps track of every Ghidra version it installs, so several versions can sit side by side and be removed cleanly later.

## Opening the Manage window

| macOS | Windows |
|---|---|
| Click **Manage Installs…** | Click **Uninstall…** |

The window lists each tracked version with its install date and location. Entries whose files are missing are shown in red.

## Multiple versions

Each version is installed separately:

- **macOS:** `Ghidra 12.1.app`, `Ghidra 12.2.app` and so on, in the install folder
- **Windows:** `ghidra_12.1_PUBLIC`, `ghidra_12.2_PUBLIC` and so on, each with its own shortcuts (e.g. **Ghidra 12.2**)

Ghidra's own user settings and projects are shared between versions. Ghidra handles that itself.

## Reinstalling a version

- **macOS:** installing a version that's already installed replaces the existing `Ghidra <version>.app`.
- **Windows:** you're asked what to do:
  - **Yes:** keep the existing files and only repair the shortcuts
  - **No:** delete the existing files and do a clean reinstall
  - **Cancel:** stop

## Repairing shortcuts (Windows)

Select a version and click **Repair Shortcuts**. This recreates its Desktop and Start Menu shortcuts if they were deleted or broken.

## Removing a version

### macOS

Select a version and click **Remove…**, then confirm.

- The `.app` is **moved to the Trash**, so you can still restore it.
- When the last version is removed, the installer's tracking data (`~/Library/Application Support/GhidraInstaller`) is removed too.
- **Show in Finder** reveals the selected app.

### Windows

Select a version and click **Uninstall Selected**, then confirm.

1. Any running Ghidra or Java processes are stopped.
2. The version folder is renamed and moved to Windows Temp. This is instant, and the window updates straight away.
3. The files are then **deleted in the background**, with progress shown in the log.
4. Its Desktop and Start Menu shortcuts are removed.
5. Ghidra's user settings (`%APPDATA%\ghidra`) are removed. These are shared by all versions, so any other installed version starts with fresh settings.

When the last version is removed, the installer also removes:
- Leftover Ghidra folders that are no longer tracked
- The empty `%LOCALAPPDATA%\Ghidra` folder

If Windows reports files as locked (for example by antivirus scanning), they're scheduled for deletion at the next restart and the log says so. Nothing else needs doing.

## What is *not* removed

- **Java:** a JDK installed by the installer is kept, because other apps may use it. See [File Locations](File-Locations) to remove it manually.
- **Your Ghidra projects:** project folders you created are never touched.
- **macOS Ghidra user settings:** `~/Library/ghidra` is kept on macOS.

---

Next: [File Locations](File-Locations)
