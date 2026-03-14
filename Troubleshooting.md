# 🔧 Troubleshooting Guide

Solutions to common problems in M-Uninstaller.

---

## 📥 Installation Issues

### ❌ Issue: "Missing .NET Runtime"

**Error message:**

This application requires the .NET Desktop Runtime 8.0.x

**Solution:**

1. **Download .NET 8.0 Desktop Runtime:**
   - Link: https://dotnet.microsoft.com/download/dotnet/8.0
   - Choose: **".NET Desktop Runtime 8.0.x"** (NOT SDK)
   - Select: **Windows x64**

2. **Install:**
   - Run downloaded file
   - Follow installation wizard
   - Restart computer

3. **Verify:**
   - Run M-Uninstaller again
   - Should work now

---

### ❌ Issue: "Windows protected your PC"

**SmartScreen warning:**
Windows Defender SmartScreen prevented an unrecognized app from starting


**Why this happens:**
- App doesn't have code signing certificate ($400+/year cost)
- New/unknown publisher
- Normal for open-source apps

**Solution:**

1. Click **"More info"** link
2. Click **"Run anyway"** button
3. App launches normally

**Alternative (if button doesn't appear):**
1. Right-click installer
2. **Properties** → **Unblock** checkbox
3. **Apply** → **OK**
4. Run installer again

---

### ❌ Issue: "Setup failed to install"

**Possible causes:**
- Insufficient permissions
- Disk space full
- Antivirus blocking
- Previous installation corrupted

**Solutions:**

**1. Run as Administrator:**
Right-click installer → "Run as administrator"

**2. Check disk space:**
Minimum 100 MB free required




**3. Disable antivirus temporarily:**
Disable → Install → Re-enable
Add M-Uninstaller to whitelist




**4. Clean previous installation:**
Delete: C:\Program Files\M-Uninstaller
Delete: %APPDATA%\M-Uninstaller
Try installing again




---

## 🚀 Runtime Issues

### ❌ Issue: Empty Program List

**Symptoms:**
- App opens but no programs show
- "0 Programs" in status bar

**Solutions:**

**1. Refresh manually:**
Press F5 or click Refresh button
Wait 5-10 seconds




**2. Run as Administrator:**
Close M-Uninstaller
Right-click icon → "Run as administrator"
Click "Yes" on UAC prompt




**3. Check UAC settings:**
Win + R → UserAccountControlSettings
Move slider to at least 3rd level
Click OK → Restart PC




**4. Verify .NET installation:**
Win + R → cmd → Enter
Type: dotnet --list-runtimes
Should show: Microsoft.WindowsDesktop.App 8.0.x




---

### ❌ Issue: "Access Denied" Error

**Error message:**
Access to the path is denied




**Cause:** Not running with admin privileges

**Solution:**

**Method 1: Right-click run**
Right-click M-Uninstaller.exe
Select "Run as administrator"
Click "Yes" on UAC prompt




**Method 2: Properties**
Right-click M-Uninstaller.exe → Properties
Compatibility tab
☑ "Run this program as an administrator"
Apply → OK




**Method 3: Shortcut**
Right-click desktop shortcut → Properties
Advanced button
☑ "Run as administrator"
OK → Apply → OK




---

### ❌ Issue: Store Apps Not Showing

**Symptoms:**
- Only desktop apps visible
- No "(Store)" apps in list

**Solutions:**

**1. Wait for PowerShell scan:**
First load takes 10-15 seconds
Status bar shows "Loading Microsoft Store apps..."
Be patient




**2. Check PowerShell:**
Win + R → powershell → Enter
Type: Get-AppxPackage
Should show list of apps
If error appears, PowerShell is disabled




**3. Enable PowerShell execution:**
Open PowerShell as Admin
Type: Set-ExecutionPolicy RemoteSigned
Press Y → Enter
Restart M-Uninstaller




**4. Verify Windows version:**
Win + R → winver → Enter
Should be Windows 10 version 1607+ or Windows 11
Store apps not supported on older versions




---

### ❌ Issue: Dark Mode Not Saving

**Symptoms:**
- Dark mode resets on restart
- Always opens in Light mode

**Solutions:**

**1. Check AppData folder:**
Win + R → %APPDATA%\M-Uninstaller → Enter
Should have settings.txt file
If missing, folder doesn't have write permissions




**2. Fix folder permissions:**
Right-click M-Uninstaller folder → Properties
Security tab → Edit button
Select your username
Allow: ☑ Full control
Apply → OK




**3. Manual setting:**
Create: %APPDATA%\M-Uninstaller\settings.txt
Content: dark
Save file
Restart M-Uninstaller




**4. Reset settings:**
Delete: %APPDATA%\M-Uninstaller\settings.txt
Restart app
Toggle dark mode again (Ctrl+D)




---

## 🗑️ Uninstall Issues

### ❌ Issue: "NSIS Error"

**Error message:**
Error launching installer
The installer you are trying to use is corrupted or incomplete




**Cause:** Program's uninstaller is broken

**Solution:**

**Use Force Uninstall:**
Select program
Right-click → "Force Uninstall"
Preview files/registry
Click "Proceed"
Manual removal completes



**⚠️ Note:** Only for desktop apps, not Store apps

---

### ❌ Issue: Uninstaller Hangs/Freezes

**Symptoms:**
- Uninstaller window not responding
- Can't click buttons
- Process stuck

**Solutions:**

**1. Wait (patience):**
Some uninstallers take 5-10 minutes
Check Task Manager for disk activity




**2. End process:**
Ctrl+Shift+Esc (Task Manager)
Find uninstaller process
Right-click → End task




**3. Force Uninstall:**
After ending stuck uninstaller:
Right-click program → Force Uninstall
Remove manually




---

### ❌ Issue: Program Still in List After Uninstall

**Symptoms:**
- Uninstalled but still shows
- Refresh doesn't remove it

**Solutions:**

**1. Refresh list:**
Press F5
Wait a few seconds




**2. Restart required:**
Some uninstallers need PC restart
Restart Windows
Open M-Uninstaller
Program should be gone




**3. Leftover registry entry:**
Program uninstalled but registry not cleaned
Use Force Uninstall to remove entry




---

### ❌ Issue: Force Uninstall Doesn't Delete Files

**Symptoms:**
- Progress shows success
- But folder still exists

**Solutions:**

**1. Files in use:**
Close program completely
Check Task Manager for processes
End related processes
Try Force Uninstall again




**2. Protected files:**
Some files locked by Windows
Restart PC
Try again after restart




**3. Manual deletion:**
Open install folder (Ctrl+L)
Delete manually
May need admin rights




---

## ⚡ Performance Issues

### ❌ Issue: Slow Loading (Takes Forever)

**Symptoms:**
- Loading over 30 seconds
- App freezes during load

**Solutions:**

**1. Normal wait time:**
5-10 seconds normal for first load
200+ programs: 15-20 seconds normal




**2. Disable antivirus scanning:**
Temporarily disable real-time protection
Load M-Uninstaller
Re-enable protection after
Add to exclusions




**3. Check disk health:**
Win + R → perfmon /report → Enter
Wait 60 seconds
Check disk warnings




**4. Close other programs:**
Close heavy programs (Chrome, games, etc.)
Free up RAM and CPU
Try loading again




---

### ❌ Issue: High CPU/Memory Usage

**Symptoms:**
- 100% CPU usage
- Computer slow/laggy
- Fan noise

**Solutions:**

**1. Normal during load:**
High CPU for 5-10 seconds is normal
PowerShell + Registry scanning intensive
Usage drops after load completes




**2. After loading still high:**
Close M-Uninstaller
Restart app
If persists, report bug on GitHub




**3. Memory leak (rare):**
Task Manager shows high RAM
Restart M-Uninstaller
Update to latest version




---

## 🖥️ UI/Display Issues

### ❌ Issue: Blurry 

**Symptoms:**
-  looks fuzzy
- Icons pixelated
- Not sharp on high DPI display

**Solutions:**

**1. DPI compatibility:**
Right-click M-Uninstaller.exe → Properties
Compatibility tab
Click "Change high DPI settings"
☑ "Override high DPI scaling behavior"
Select: "System (Enhanced)"
Apply → OK




**2. Windows scaling:**
Settings → Display
Scale: Set to 100% or 125%
Higher values may cause blur




**3. Restart app:**
Close and reopen M-Uninstaller
Changes apply




---

### ❌ Issue: Window Too Small/Large

**Solutions:**

**1. Resize window:**
Drag edges to resize
Click maximize button




**2. Default size:**
Close app
Delete: %APPDATA%\M-Uninstaller
Restart app (resets to default)




**⚠️ Note:** Window size doesn't save in v1.0

---

### ❌ Issue: UI Elements Missing

**Symptoms:**
- Buttons not visible
-  cut off
- Overlapping elements

**Solutions:**

**1. Screen resolution:**
Minimum: 1024x768 resolution
Recommended: 1920x1080 or higher




**2. Reset window:**
Alt+Space → Maximize
Or close and reopen




---

## 🔄 Batch Uninstall Issues

### ❌ Issue: Batch Stops After First Program

**Symptoms:**
- Only uninstalls one program
- Doesn't continue to next

**Cause:** Waiting for user interaction

**Solution:**
Uninstaller window opens
Complete that uninstall
Click "OK" on next popup
Next program uninstalls
Repeat for all



**This is by design** - safety feature

---

### ❌ Issue: Too Many Confirmation Popups

**Symptoms:**
- Popup for every single program
- Click OK 50 times

**Why:** Safety to prevent accidental mass removal

**Workaround:**
No way to skip in v1.0
Future version may add "Don't ask again" option




**Alternative:**
Uninstall programs individually
Faster than batch for <5 programs




---

## 🏪 Store Apps Issues

### ❌ Issue: Can't Force Uninstall Store Apps

**Error:** "Force Uninstall not available for Store apps"

**Explanation:**
Store apps use different technology (UWP/MSIX)
Force Uninstall only for traditional desktop apps
Use normal Uninstall for Store apps




---

### ❌ Issue: Store App Uninstall Failed

**Solutions:**

**1. PowerShell manual removal:**
Win + X → Windows PowerShell (Admin)
Type: Get-AppxPackage AppName | Remove-AppxPackage
Replace AppName with program name




**2. Windows Settings:**
Settings → Apps → Installed apps
Find Store app
Click ... → Uninstall




---

## ⌨️ Keyboard Shortcut Issues

### ❌ Issue: Shortcuts Not Working

**Solutions:**

**1. Focus window:**
Click on M-Uninstaller window
Then try shortcut




**2. Conflicting software:**
Some programs override shortcuts
Close other programs
Try again




**3. Keyboard layout:**
Shortcuts designed for English (US) keyboard
Switch keyboard layout




---

## 🔍 Search Issues

### ❌ Issue: Search Not Finding Programs

**Solutions:**

**1. Check spelling:**
Type partial name
Case doesn't matter




**2. Search in Publisher too:**
Search looks in both Name and Publisher
Try company name




**3. Refresh list:**
Press F5
Program might not be loaded




---

## 🆘 Other Issues

### ❌ Issue: Can't Uninstall M-Uninstaller Itself

**Solution:**
Windows Settings → Apps → M-Uninstaller → Uninstall
Or Control Panel → Programs and Features
Or Start Menu → Right-click M-Uninstaller → Uninstall




**Ironic note:** Can't use M-Uninstaller to uninstall itself! 😄

---

### ❌ Issue: Settings Reset After Windows Update

**Cause:** Windows updates sometimes clear AppData

**Solution:**
Re-toggle Dark mode (saves again)
Or manually create settings file




---

## 📝 Error Messages Reference

| Error | Meaning | Solution |
|-------|---------|----------|
| "Access Denied" | No admin rights | Run as administrator |
| "NSIS Error" | Corrupted uninstaller | Use Force Uninstall |
| "Missing .NET" | Runtime not installed | Install .NET 8.0 |
| "Path not found" | Invalid install location | Use Force Uninstall |
| "Registry access failed" | Permission issue | Run as admin |

---

## 🐛 Reporting Bugs

If issue not listed here:

**1. Check GitHub Issues:**
https://github.com/myselfmk061/M-Uninstaller/issues
Search existing issues




**2. Create new issue:**
Click "New Issue"
Include:

Windows version (Win+R → winver)
M-Uninstaller version
Steps to reproduce
Screenshots (if possible)
Error messages



**3. Provide details:**
More info = faster fix
Screenshots help a lot




---

## 📚 Still Need Help?

- ❓ Check [FAQ](FAQ)
- 📖 Read [User Manual](User-Manual)
- 💬 Ask on [GitHub Discussions](https://github.com/myselfmk061/M-Uninstaller/discussions)
- 🐛 Report [GitHub Issues](https://github.com/myselfmk061/M-Uninstaller/issues)

---

[← Back to FAQ](FAQ) | [Next: Developer Guide →](Developer-Guide)