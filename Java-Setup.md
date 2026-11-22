# Java Setup

Ghidra needs a specific minimum version of the Java Development Kit (JDK). For example, Ghidra 12.2 needs Java 25. The installer handles this for you.

## 1. Working out which Java is needed

The installer asks Ghidra itself:

1. **Ghidra's `support/LaunchSupport.jar`:** this is the same tool Ghidra uses to check Java when it starts. The installer runs it and reads the required version from its output. This stays correct for future Ghidra releases.
2. **Ghidra's launch files:** if that gives no answer, the installer reads `support/launch.properties` and the launch scripts, and the highest version mentioned wins.
3. **Fallback:** if neither works, it assumes **Java 25**.

## 2. Looking for a JDK you already have

The installer uses any existing JDK that's new enough, and picks the newest suitable one.

**macOS** looks in:
- `JAVA_HOME`
- `~/Library/Java/JavaVirtualMachines` (where the installer puts Temurin)
- `/Library/Java/JavaVirtualMachines` (standard JDK installers, `brew install --cask temurin`)
- Homebrew `openjdk` formulae (`/opt/homebrew` and `/usr/local`)
- SDKMAN (`~/.sdkman/candidates/java`)
- Every JDK macOS knows about (`/usr/libexec/java_home -V`)

On a Mac with no JDK, the installer never runs `/usr/bin/java` directly. Doing so would bring up Apple's "Install Java" pop-up.

**Windows** looks in:
- The JDK the installer itself installed
- `JAVA_HOME`
- `Program Files` folders for Eclipse Adoptium, Microsoft, Amazon Corretto, BellSoft and Oracle (`Java`)
- `java` on your `PATH`

## 3. Installing Java if needed

If nothing suitable is found, the installer installs **Eclipse Temurin** (OpenJDK from the Eclipse Foundation):

| | macOS | Windows |
|---|---|---|
| **Method** | Downloads from the Adoptium API, verified against Adoptium's SHA-256 | **winget** (`EclipseAdoptium.Temurin.<version>.JDK`), which checks hashes itself; if winget isn't available, a direct download from Adoptium, verified against Adoptium's SHA-256 |
| **Installed to** | `~/Library/Java/JavaVirtualMachines/` | Where winget puts it, or `%LOCALAPPDATA%\GhidraInstaller\jdk` |
| **Admin rights** | Not needed | Not needed for the direct download |

If Adoptium doesn't have the exact version yet, the installer uses the **next newer** version. A newer JDK always meets Ghidra's minimum. The installer never uses an older one.

On macOS, the JDK is installed with a proper `Info.plist`, so `/usr/libexec/java_home` and other apps can find it too.

## 4. How Ghidra finds Java when it runs

- **macOS:** each `Ghidra <version>.app` contains a small launcher. When the app opens, it finds a JDK that meets *that release's* minimum version and starts Ghidra with it.
- **Windows:** `launch_ghidra.bat` sets `JAVA_HOME` to the JDK chosen at install time, then runs `ghidraRun.bat`.

## Using your own JDK

Install any JDK that meets the minimum version (Temurin, Zulu, Corretto, Oracle, etc.) before running the installer. It will be found and used, and no extra download happens.

---

Next: [Managing Installations](Managing-Installations)
