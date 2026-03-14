# 📥 Installation Guide

Complete guide to install M-Uninstaller on your Windows PC.

---

## 📋 Before Installing

### System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Operating System** | Windows 10/11 (64-bit) |
| **Runtime** | .NET 8.0 (included in installer) |
| **Permissions** | Administrator rights required |
| **Disk Space** | ~50 MB |
| **RAM** | 100 MB minimum |

---

## 🎯 Method 1: Using Installer (Recommended)

### Step 1: Download Installer

1. Go to [Releases](https://github.com/myselfmk061/M-Uninstaller/releases) page
2. Find latest version (v1.0)
3. Download **`M-Uninstaller_Setup_v1.0.exe`**

### Step 2: Run Installer

1. **Double-click** downloaded file
2. **Windows SmartScreen** might appear: "Windows protected your PC"
→ Click "More info"
→ Click "Run anyway"
3. **User Account Control (UAC)** prompt:
"Do you want to allow this app to make changes?"
→ Click "Yes"

### Step 3: Installation Wizard

1. **Welcome Screen**
- Read welcome message
- Click **"Next"**

2. **License Agreement**
- Read MIT License
- Click **"I Agree"**

3. **Choose Install Location**
Default: C:\Program Filesx86\M-Uninstaller\

- Keep default or **"Browse"** to change
- Click **"Next"**

4. **Select Shortcuts**
- ✅ Create Desktop Shortcut
- ✅ Create Start Menu Shortcut
- Click **"Next"**

5. **Ready to Install**
- Review settings
- Click **"Install"**

6. **Installing**
- Progress bar shows installation
- Wait for completion

7. **Completion**
- ✅ Launch M-Uninstaller
- Click **"Finish"**

### Step 4: First Launch

1. **UAC prompt** appears again (normal - app needs admin rights)
2. Click **"Yes"**
3. **Program list loads** automatically
4. **Ready to use!**

---

## 💾 Method 2: Portable Version

### When to use?
- No installation needed
- Run from USB drive
- Quick testing
- No admin rights for installation

### Steps:

1. **Download** `M-Uninstaller.exe` from [Releases](https://github.com/myselfmk061/M-Uninstaller/releases)

2. **Create folder** (optional):
C:\Tools\M-Uninstaller\


3. **Copy** `M-Uninstaller.exe` to folder

4. **Right-click** → **"Run as Administrator"**

5. **UAC prompt** → Click **"Yes"**

6. **App launches** → Programs load

**Note:** Settings save to `%APPDATA%\M-Uninstaller\`

---

## 🛠️ Method 3: Build from Source

### Requirements:
- Visual Studio 2022
- .NET 8.0 SDK
- Git (optional)

### Steps:

1. **Download Source:**
- **Option A (Git):**
  ```bash
  git clone https://github.com/myselfmk061/M-Uninstaller.git
  cd M-Uninstaller
  ```
- **Option B (ZIP):**
  - Go to repository
  - Click **"Code"** → **"Download ZIP"**
  - Extract ZIP

2. **Open Solution:**
- Double-click `M-Uninstaller.sln`
- Or open in Visual Studio

3. **Restore Packages:**
- Visual Studio does automatically
- Or: Right-click solution → **"Restore NuGet Packages"**

4. **Build:**
- Set mode to **"Release"** (top toolbar)
- Press **Ctrl+Shift+B**

5. **Find EXE:**
bin\Release\net8.0-windows\M-Uninstaller.exe


6. **Run:**
- Right-click → **"Run as Administrator"**

---

## ✅ Verify Installation

### Check if installed correctly:

1. **Start Menu:**
- Press Windows key
- Type "M-Uninstaller"
- Should appear in results

2. **Desktop:**
- Look for M-Uninstaller icon

3. **Programs List:**
- Open Windows Settings
- Apps → Installed apps
- Search "M-Uninstaller"

---

## 🔄 Updating

### Update to new version:

1. **Uninstall old version** (optional - installer can upgrade)
2. **Download new installer**
3. **Run installer** → It will upgrade

**Note:** Settings are preserved in `%APPDATA%\M-Uninstaller\`

---

## 🗑️ Uninstalling M-Uninstaller

### Method 1: Windows Settings
1. Press **Win + I** (Settings)
2. **Apps** → **Installed apps**
3. Find **"M-Uninstaller"**
4. Click **"..."** → **"Uninstall"**

### Method 2: Control Panel
1. **Win + R** → `appwiz.cpl` → **Enter**
2. Find **"M-Uninstaller"**
3. Right-click → **"Uninstall"**

### Method 3: Start Menu
1. Find **M-Uninstaller** in Start Menu
2. Right-click → **"Uninstall"**

---

## 🆘 Installation Issues?

### Issue: "Missing .NET Runtime"

**Solution:**
1. Download .NET 8.0 Desktop Runtime
2. Link: https://dotnet.microsoft.com/download/dotnet/8.0
3. Install → Restart M-Uninstaller

### Issue: "Windows protected your PC"

**Solution:**
1. Click **"More info"**
2. Click **"Run anyway"**
3. Normal for apps without code signing certificate

### Issue: "Setup failed"

**Solutions:**
- Run as Administrator
- Disable antivirus temporarily
- Check disk space
- Restart PC and try again

### Issue: "Can't find in Start Menu"

**Solutions:**
- Search in Apps list
- Check Desktop
- Reinstall

---

## 📚 Next Steps

After installation:
- 📖 Read [User Manual](User-Manual)
- ⌨️ Learn [Keyboard Shortcuts](Keyboard-Shortcuts)
- ❓ Check [FAQ](FAQ)

---

[← Back to Home](Home) | [Next: User Manual →](User-Manual)