# Building from Source

## Repository contents

| File | Purpose |
|---|---|
| `ghidra_installer_macOS.py` | The macOS installer |
| `ghidra_installer_windows.py` | The Windows installer |
| `ghidra_installer.py` | Earlier macOS script, kept for reference |
| `build_installer_app.py` | Builds `GhidraInstaller.app` on macOS |
| `build_installer_windows.bat` | Builds the Windows version |
| `requirements.txt` | Build-time packages (PyInstaller, certifi) |
| `screenshots/` | Images used in the README and wiki |

## Running the scripts directly

Both installers use **only the Python standard library**: tkinter, urllib, ssl, zipfile and so on. You just need **Python 3.8 or later with tkinter**.

**macOS:**

```
python3 ghidra_installer_macOS.py
```

The [python.org](https://www.python.org/downloads/macos/) installer includes tkinter. With Homebrew Python, install it with `brew install python-tk`.

**Windows:**

```
python ghidra_installer_windows.py
```

The python.org installer includes tkinter (keep the **tcl/tk and IDLE** option ticked).

### Debug mode (macOS)

To print a detailed startup trace, including the Python/Tk versions, the theme and the window layout chosen, run:

```
GHIDRA_DEBUG=1 python3 ghidra_installer_macOS.py
```

If startup hangs, it also prints a stack dump after 10 seconds. The first line of the Activity log always shows the Python, Tk and macOS versions.

## Building the macOS app

On a Mac, from the repository folder, run:

```
python3 build_installer_app.py
```

The builder:

1. Installs **PyInstaller** and **certifi** if they're missing. pip has its own certificates, so this works on a fresh Mac.
2. Makes the app icon from the Ghidra icon embedded in the script, so no download is needed. To use a different icon, put `Ghidra.icns`, `ghidra.png` or `ghidra.ico` next to the script.
3. Bundles Python, tkinter/Tcl-Tk and certifi's CA certificates into `GhidraInstaller.app`.
4. Strips extended attributes and **ad-hoc signs** the app.

Output: `GhidraInstaller.app` next to the script. Zip it for distribution:

```
ditto -c -k --keepParent GhidraInstaller.app GhidraInstaller_MacOS.zip
```

**Architecture:** the app is built for the architecture of the Python that runs the builder. Building with an arm64 Python gives an Apple Silicon app. For an Intel or universal build, run the builder with an x86_64 or universal2 Python.

You can install the build packages yourself first:

```
pip install -r requirements.txt
```

## Building the Windows version

On Windows, from the repository folder, run:

```
build_installer_windows.bat
```

Zip the output as `GhidraInstaller_Windows.zip` for distribution.

## Contributing

Bug reports, suggestions and pull requests are welcome. When reporting a bug, please include:
- your OS version and Mac model or Windows edition
- the Ghidra version you were installing
- the contents of the **Activity** log, which you can select and copy

---

Next: [Troubleshooting](Troubleshooting)
