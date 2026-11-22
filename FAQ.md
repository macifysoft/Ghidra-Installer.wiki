# FAQ

**Is this an official Ghidra tool?**
No. It's an independent community project and isn't affiliated with or endorsed by the NSA or the Ghidra team.

**Is it safe? Does it modify Ghidra?**
Ghidra is downloaded from the official [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra/releases) releases over HTTPS and verified against its published SHA-256. Java comes from [Adoptium](https://adoptium.net/) and is verified the same way. If a checksum doesn't match, the file is deleted and nothing is installed. Ghidra's files aren't changed. On macOS, the installer wraps Ghidra in an app and compiles the native components from Ghidra's own source when a release doesn't include them. The installer's own source code is in the repository for anyone to check.

**Does it cost anything?**
No, it's free.

**Do I need admin rights?**
- **macOS:** only to install into `/Applications`, which most Mac users can already do. Installing Xcode Command Line Tools may also ask for your password.
- **Windows:** no. Everything installs into your user profile.

**Does it work on Intel Macs?**
The released app is built for **Apple Silicon**. You can run `ghidra_installer_macOS.py` directly with Python on an Intel Mac, or build an Intel app yourself. See [Building from Source](Building-from-Source).

**Can I install older Ghidra versions?**
Yes, any of the 10 most recent releases listed in the **Version** menu.

**Can I have several versions installed?**
Yes. Each version is installed separately and has its own app or shortcuts. See [Managing Installations](Managing-Installations).

**I already have Java. Will it install another one?**
Not if yours is new enough. The installer looks in all the usual places and uses an existing JDK that meets Ghidra's minimum version. See [Java Setup](Java-Setup).

**Why does the macOS install sometimes take 5–10 minutes longer?**
Some Ghidra releases don't include pre-built macOS native components (decompiler, Sleigh). The installer compiles them from Ghidra's source so that Ghidra works fully on your Mac.

**Will removing Ghidra delete my projects?**
No. Your project folders are never touched. See [Managing Installations](Managing-Installations) for exactly what is removed.

**How do I update to a new Ghidra release?**
Open the installer, choose the new version and click **Download & Install**. Older versions stay installed until you remove them.

**Where are things installed?**
See [File Locations](File-Locations).
