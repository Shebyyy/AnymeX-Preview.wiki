# Installation Guide

This guide will help you install AnymeX on your device.

## 📌 Quick Platform Selection

| Platform | Recommended Version |
|----------|-------------------|
| **Android (ARM64)** | Modern phones (2016+) |
| **Android (ARMEABI-v7a)** | Older/budget Android devices |
| **Android (Universal)** | Works on all devices |
| **Android (x86_64)** | Tablets/emulators with Intel chip |
| **iOS** | iPhone/iPad (via AltStore/sideload) |
| **Linux (AppImage)** | Standalone, click-to-run |
| **Linux (RPM)** | Fedora, CentOS, RPM-based distros |
| **Linux (ZIP)** | Manual setup or portable use |
| **Linux (AUR)** | Arch Linux - `anymex-bin` |
| **Windows (ZIP)** | Portable version (no installer) |
| **Windows (Installer)** | Standard installation |

---

## 📱 Android Installation

### Checking Your Device Architecture

Before downloading, check your device's CPU architecture:

**Recommended Apps:**
- [CPU-Z](https://play.google.com/store/apps/details?id=com.cpuid.cpu_z)
- [Droid Info](https://play.google.com/store/apps/details?id=com.inkwired.droidinfo)

### Installation Steps

1. **Download** the appropriate APK from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Enable** installation from unknown sources in your device settings
3. **Install** the APK file
4. **Launch** AnymeX and connect your accounts

### Troubleshooting Android Installation

| Issue | Solution |
|-------|----------|
| "Install blocked" | Enable "Install from unknown sources" in Settings |
| "App won't open" | Clear app data or try reinstalling |
| "Architecture mismatch" | Verify your CPU architecture and download the correct version |

---

## 🍎 iOS Installation

### AltStore Installation (Recommended)

1. **Install AltStore** on your iOS device
2. **Add the AnymeX source** to AltStore:
   - Open the AltStore source URL or scan the QR code from the README
3. **Download and install** AnymeX through AltStore

### SideStore Installation

1. **Install SideStore** on your iOS device
2. **Add the AnymeX source**:
   ```
   sidestore://source?url=https://raw.githubusercontent.com/RyanYuuki/AnymeX/refs/heads/main/repo/source.json
   ```
3. **Install** AnymeX from the source

### Feather Installation

1. **Install Feather** on your iOS device
2. **Add the AnymeX source**:
   ```
   feather://source/https://raw.githubusercontent.com/RyanYuuki/AnymeX/refs/heads/main/repo/source.json
   ```
3. **Install** AnymeX

### Notes

- iOS installation requires a computer with AltServer installed
- You'll need to refresh the app every 7 days (free AltStore) or 1 year (paid AltStore)
- Make sure you have the latest version of the sideloading tool

---

## 💻 Windows Installation

### Method 1: Installer (Recommended)

1. **Download** `AnymeX-x86_64-<version>-Installer.exe` from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Run** the installer as Administrator
3. **Follow** the installation wizard
4. **Launch** AnymeX from the Start Menu or desktop shortcut

### Method 2: ZIP (Portable)

1. **Download** `AnymeX-Windows.zip` from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Extract** the ZIP file to your desired location
3. **Run** `anymex.exe`

### Method 3: Chocolatey

**Install Chocolatey** (if not already installed):
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

**Install AnymeX:**
```powershell
choco install com.ryan.anymex
```

**Update AnymeX:**
```powershell
choco upgrade com.ryan.anymex
```

### Method 4: Scoop

**Install Scoop** (if not already installed):
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex
```

**Add AnymeX Bucket:**
```powershell
scoop bucket add Anymex https://github.com/MiraiEnoki/Anymex_Scoop
```

**Install AnymeX:**
```powershell
scoop install anymex
```

**Update AnymeX:**
```powershell
scoop update anymex
```

---

## 🐧 Linux Installation

### Method 1: AppImage (Universal)

1. **Download** `AnymeX.AppImage` from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Make it executable:**
   ```bash
   chmod +x AnymeX.AppImage
   ```
3. **Run** it:
   ```bash
   ./AnymeX.AppImage
   ```

### Method 2: RPM (Fedora, CentOS, RHEL)

1. **Download** the RPM file from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Install** using your package manager:
   ```bash
   sudo dnf install AnymeX-<version>.rpm
   # or
   sudo yum install AnymeX-<version>.rpm
   ```

### Method 3: ZIP

1. **Download** the ZIP file from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Extract** the archive:
   ```bash
   unzip AnymeX-Linux.zip
   ```
3. **Run** the executable:
   ```bash
   ./anymex
   ```

### Method 4: AUR (Arch Linux)

**Install from AUR:**
```bash
yay -S anymex-bin
# or using paru
paru -S anymex-bin
# or manually
git clone https://aur.archlinux.org/anymex-bin.git
cd anymex-bin
makepkg -si
```

**Update:**
```bash
yay -S anymex-bin
```

---

## 🍎 macOS Installation

1. **Download** the macOS DMG from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. **Open** the DMG file
3. **Drag** AnymeX to your Applications folder
4. **Launch** from Applications

**Note:** On first launch, you may need to right-click and select "Open" if you get a security warning.

---

## 🔧 Post-Installation Setup

### 1. Connect Your Accounts

1. Open AnymeX
2. Go to **Settings** → **Accounts**
3. Select a service (AniList, MAL, or Simkl)
4. Follow the authentication flow

### 2. Configure Extensions (Optional)

1. Go to **Settings** → **Extensions**
2. Add extension repositories
3. Enable desired extensions

### 3. Customize Your Experience

1. Go to **Settings** → **UI**
2. Choose your preferred theme (Light/Dark)
3. Customize card styles and carousel layouts
4. Configure player/reader controls

### 4. Enable Features (Optional)

- **Discord Rich Presence** - Show what you're watching/reading
- **Backup & Restore** - Enable automatic backups
- **Notifications** - Set up release notifications
- **Comments** - Join the community discussions

---

## 🔄 Updating AnymeX

### Windows (Chocolatey)
```powershell
choco upgrade com.ryan.anymex
```

### Windows (Scoop)
```powershell
scoop update anymex
```

### Linux (AUR)
```bash
yay -S anymex-bin
```

### Manual Update (All Platforms)

1. Download the latest version from the [Releases page](https://github.com/RyanYuuki/AnymeX/releases)
2. Install over the existing version
3. Your data will be preserved

---

## ❗ Troubleshooting

### Installation Fails

1. **Check system requirements**
   - Android: Android 5.0+ recommended
   - iOS: iOS 13.0+ recommended
   - Windows: Windows 10+ recommended
   - Linux: Most modern distributions supported
   - macOS: macOS 10.14+ recommended

2. **Verify download integrity**
   - Redownload the file if the installation fails

3. **Check antivirus/security software**
   - Temporarily disable antivirus if it blocks installation

### App Won't Open

1. **Clear app data** (mobile) or reinstall
2. **Check for updates**
3. **Verify system compatibility**
4. **Check permissions**

### Authentication Issues

1. Verify your internet connection
2. Check service status (AniList/MAL/Simkl)
3. Try logging in again
4. Clear app cache and retry

For more help, visit the [Troubleshooting](Troubleshooting) page.

---

## 📥 Download Links

- [Latest Release](https://github.com/RyanYuuki/AnymeX/releases/latest)
- [All Releases](https://github.com/RyanYuuki/AnymeX/releases)

---

*For help with installation, join our [Discord](https://discord.gg/5gAHhMvTcx) or check the [FAQ](FAQ).*
