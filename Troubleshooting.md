# Troubleshooting

The **Activity** log shows every step the installer takes, and is usually the quickest way to see what went wrong. Copy it into any bug report.

## macOS

### "GhidraInstaller.app can't be opened" / "Apple could not verify…"
The installer isn't notarised. **Right-click › Open** the first time, or click **Open Anyway** in **System Settings › Privacy & Security**. See [Installation](Installation).

### The installer asks for Command Line Tools
Ghidra's macOS native components are compiled with Apple's tools. Click to install them and let Apple's installer finish; the installer waits up to 20 minutes. To install them yourself beforehand:

```
xcode-select --install
```

### The native build fails
- Check the Command Line Tools are installed: `xcode-select -p` should print a path.
- Make sure you have an internet connection, because the build downloads Gradle dependencies.
- If the tools are broken, reinstall them:

  ```
  sudo rm -rf /Library/Developer/CommandLineTools
  xcode-select --install
  ```

### Ghidra says it needs a newer Java
Run the installer again for that version. It detects the required version and installs it. Or install a newer JDK yourself; see [Java Setup](Java-Setup).

### A newly installed Ghidra app won't open
- Open it from Applications once with **right-click › Open**.
- Check the Activity log for errors in step 4 (the native build).

### SSL / certificate errors when running from source
The python.org installer doesn't trust any HTTPS certificates until you run **Install Certificates.command**:

```
open "/Applications/Python 3.x/Install Certificates.command"
```

Replace `3.x` with your version. The built app doesn't need this, because it carries its own certificates.

## Windows

### "Windows protected your PC"
That's SmartScreen. Click **More info › Run anyway**.

### winget isn't available or fails
That's fine: the installer falls back to downloading Temurin directly from Adoptium. To get winget, install **App Installer** from the Microsoft Store.

### Uninstall says a restart is needed
Some files were locked, usually by antivirus scanning or Windows Search indexing. They've been scheduled for deletion and will be gone after your next restart.

### A shortcut doesn't work
Open **Uninstall…**, select the version and click **Repair Shortcuts**.

### Ghidra won't start from the shortcut
To see Ghidra's own error output, run the launcher with a console. Open the version folder, then double-click `launch_ghidra.bat`.

## Both platforms

### "Download failed verification"
The downloaded file didn't match its published SHA-256 checksum, so the installer deleted it and installed nothing. Usually this means the download was corrupted. Click **Download & Install** again. If it keeps happening:
- Try another network, or turn off any VPN or proxy.
- Check whether antivirus or a corporate web filter is scanning or rewriting downloads.
- Report it with the Activity log, which shows the expected and actual checksums.

If a release has no published checksum, the log shows a warning and the SHA-256 field says **(not verified)**. The install continues.

### The version list says "Fetching releases…" forever, or is empty
The installer couldn't reach the GitHub API. Check your internet connection, VPN, proxy or firewall. GitHub also limits anonymous API requests to 60 per hour; if you've hit that limit, wait an hour.

### The download is slow or fails partway
Click **Cancel** and start again. Downloads come straight from GitHub's servers, so speed depends on GitHub and your connection.

### Still stuck?
Open an issue at [github.com/macifysoft/Ghidra-Installer/issues](https://github.com/macifysoft/Ghidra-Installer/issues) with your OS version, the Ghidra version and the Activity log.

---

Next: [FAQ](FAQ)
