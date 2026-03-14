# 📖 User Manual

Complete guide to using M-Uninstaller effectively.

---

## 🖥️ Interface Overview

### Main Window Layout

┌─────────────────────────────────────────────────────┐
│ 🔄 Refresh 🗑️ Uninstall Search: [____] 🌙 │ ← Toolbar
├─────────────────────────────────────────────────────┤
│ Program Name Publisher Version Size │
│ ─────────────────────────────────────────────────── │
│ Google Chrome Google LLC 120.0 250MB │
│ Mozilla Firefox Mozilla 121.0 180MB │ ← Program List
│ Spotify (Store) Spotify AB 1.2.25 Unknown│
│ Visual Studio Code Microsoft 1.85 320MB │
├─────────────────────────────────────────────────────┤
│ Name: Google Chrome │
│ Version: 120.0.6099.130 │ ← Details Panel
│ Publisher: Google LLC │
├─────────────────────────────────────────────────────┤
│ 150 Programs (5 Store Apps) | Selected: 1 | 5.2 GB │ ← Status Bar
└─────────────────────────────────────────────────────┘



---

## 🚀 Basic Operations

### 1. Viewing Installed Programs

**On launch:**
- Program list loads automatically
- Shows desktop + Microsoft Store apps
- Wait 5-10 seconds for complete scan

**Manual refresh:**
- Click **🔄 Refresh** button
- Or press **F5** key
- Or press **Ctrl+R**

**Program information:**
- **Name** - Application name
- **Publisher** - Developer/Company
- **Version** - Version number
- **Size** - Disk space (if available)
- **Install Date** - Installation date (if available)

---

### 2. Searching Programs

**Method 1: Search Box**
1. Click search box (top-right)
2. Type program name
3. List filters in real-time

**Method 2: Keyboard**
1. Press **Ctrl+F**
2. Search box gets focus
3. Type to search

**Clear search:**
- Press **Esc** key
- Or clear search box manually

**Search tips:**
- Type partial names (e.g., "chro" finds Chrome)
- Case-insensitive
- Searches in Name and Publisher

---

### 3. Selecting Programs

**Single select:**
- Click on program name

**Multiple select:**
- Hold **Ctrl** + Click programs
- Selected programs highlight

**Range select:**
- Click first program
- Hold **Shift** + Click last program
- All between selected

**Select all:**
- Press **Ctrl+A**
- Or Right-click → Select All

---

### 4. Uninstalling Programs

#### Method A: Toolbar Button
1. Select program
2. Click **🗑️ Uninstall** button
3. Confirmation dialog appears
4. Click **"Yes"**
5. Official uninstaller launches

#### Method B: Keyboard
1. Select program
2. Press **Delete** key (or **Ctrl+U**)
3. Confirm → **"Yes"**

#### Method C: Right-Click Menu
1. Right-click on program
2. Select **"Uninstall"**
3. Confirm

#### Method D: Double-Click
1. Double-click program
2. Confirm

**After uninstall:**
- Uninstaller window opens
- Follow uninstaller prompts
- Press **F5** to refresh list after completion

---

## ⚡ Advanced Features

### Force Uninstall

**What is it?**
- Removes programs manually
- Deletes files + registry entries
- Use when normal uninstall fails

**When to use:**
- Uninstaller is broken/corrupted
- "NSIS Error" appears
- Program won't uninstall normally
- Leftover entries after uninstall

**How to use:**

1. Select program
2. Right-click → **"Force Uninstall"**
3. **⚠️ Warning dialog** appears
4. Click **"Yes"**

5. **Preview Window** opens showing:
   - Registry entry
   - Install folder
   - All files to delete
   - Total item count
   - Total size

6. **Review carefully**
7. Click **"✔️ Proceed with Uninstall"**

8. **Progress Window** shows:
   - 🗑️ Removing Registry Entry...
   - 📁 Deleting Installation Folder...
   - Progress bar (0-100%)
   - Current action

9. **Completion:**
   - ✅ Success message
   - List refreshes automatically

**Important notes:**
- ⚠️ **Only for Desktop apps** (not Store apps)
- ⚠️ **Cannot undo** - permanent deletion
- ⚠️ **Use cautiously** - can break related software

---

### Batch Uninstall

**What is it?**
- Uninstall multiple programs at once
- One-by-one automatic process

**How to use:**

1. **Select multiple programs:**
   - Hold **Ctrl** + Click programs
   - Or **Ctrl+A** for all

2. **Start batch:**
   - Right-click → **"🗑️ Batch Uninstall"**
   - Or press **Ctrl+Shift+B**

3. **Confirmation:**
   - Shows list of selected programs
   - Total count displayed
   - Click **"Continue"**

4. **Process:**
   - Each program uninstalls one by one
   - Progress dialog shows:
     - Current program (3/10)
     - Success count
     - Failed count
   - Click **OK** to proceed to next
   - Click **Cancel** to stop

5. **Completion:**
   - Summary shows results
   - List refreshes

**Tips:**
- Close running programs first
- Some uninstallers need interaction
- Can take time for many programs

---

### Dark Mode

**Enable/Disable:**
- Click **🌙 Dark Mode** button (top-right)
- Or press **Ctrl+D**

**Features:**
- Eye-friendly dark colors
- Less eye strain in low light
- Settings save automatically
- Persists on restart

**Visual changes:**
- Background: Dark gray
- Text: White
- Store apps: Cyan color
- Desktop apps: White color

---

## 🎨 Understanding Program Types

### Desktop Applications

**Characteristics:**
- Traditional Win32 programs
- Installed via .exe or .msi
- Listed in black/white text
- Examples: Chrome, Firefox, Adobe

**Uninstall method:**
- Runs official uninstaller
- Registry-based detection

---

### Microsoft Store Apps

**Characteristics:**
- Modern UWP/MSIX apps
- Installed via Microsoft Store
- **Marked with "(Store)" suffix**
- **Listed in blue (Light) / cyan (Dark) color**
- Examples: Spotify, Netflix, WhatsApp

**Uninstall method:**
- PowerShell removal
- Different from desktop apps
- Faster uninstall process

**Important:**
- Force Uninstall **NOT available** for Store apps
- Use normal Uninstall only

---

## 🎯 Tips & Best Practices

### Before Uninstalling

✅ **Do:**
- Close the program completely
- Check Task Manager for running processes
- Backup important data
- Create system restore point

❌ **Don't:**
- Uninstall programs you don't recognize
- Remove system apps
- Force uninstall without trying normal first

---

### Performance Tips

**Faster loading:**
- Takes 5-10 seconds on first launch
- Subsequent refreshes are faster

**Reduce clutter:**
- Uninstall unused programs regularly
- Use search to find specific apps

---

### Keyboard Navigation

**Faster workflow:**
- Use shortcuts (see [Keyboard Shortcuts](Keyboard-Shortcuts))
- Navigate with arrow keys
- Enter to uninstall

---

## 📊 Status Bar Information

Bottom status bar shows:
150 Programs (5 Store Apps) | Selected: 2 | Total: 5.2 GB



**Updates in real-time** based on selection and filters.

---

## 🔄 Sorting Programs

**Click column headers to sort:**

| Column | Click 1 | Click 2 |
|--------|---------|---------|
| Program Name | A-Z | Z-A |
| Publisher | A-Z | Z-A |
| Version | Low-High | High-Low |
| Size | Small-Large | Large-Small |
| Install Date | Old-New | New-Old |

**Visual indicator:**
- Arrow shows sort direction
- One column active at a time

---

## 🆘 Common Questions

### "Why some sizes show 'Unknown'?"
Not all programs store size info in registry.

### "Can I recover uninstalled programs?"
No - uninstall is permanent. Reinstall from original source.

### "What happens to my data?"
Most uninstallers ask if you want to keep data. Read prompts carefully.

### "Is it safe to uninstall everything?"
No - only uninstall programs you installed. Don't remove system apps.

---

## 📚 Next Steps

- Learn [Keyboard Shortcuts](Keyboard-Shortcuts)
- Check [FAQ](FAQ) for common questions
- See [Troubleshooting](Troubleshooting) if issues occur

---

[← Back to Home](Home) | [Next: Shortcuts →](Keyboard-Shortcuts)

↑ ↑ ↑ ↑
Total Store Selected Total disk
count count count space used