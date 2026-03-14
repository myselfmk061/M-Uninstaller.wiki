# ❓ Frequently Asked Questions

Common questions and answers about M-Uninstaller.

---

## 📥 Installation & Setup

### Q: Is M-Uninstaller free?
**A:** Yes! Completely **free** and **open-source** under MIT License.

### Q: What are the system requirements?
**A:** 
- Windows 10 or Windows 11 (64-bit)
- .NET 8.0 Runtime (included in installer)
- Administrator privileges
- ~50 MB disk space

### Q: Do I need to uninstall Windows' built-in uninstaller?
**A:** No. M-Uninstaller works alongside Windows Settings. You can use both.

### Q: Can I use it on Windows 7 or 8?
**A:** No. Only **Windows 10/11** supported due to .NET 8.0 requirement.

### Q: Does it work on 32-bit Windows?
**A:** No. Only **64-bit** systems supported.

---

## 🔒 Safety & Privacy

### Q: Is it safe to use?
**A:** Yes. 
- ✅ Open-source code (review on GitHub)
- ✅ No hidden processes
- ✅ No network connections
- ✅ No ads or spyware

### Q: Does it collect any data?
**A:** **No.** Zero telemetry. Completely offline. No data collection whatsoever.

### Q: Why does it need Administrator rights?
**A:** Required to:
- Access system registry
- Uninstall programs
- Delete protected files
- Run uninstallers

### Q: Will my antivirus flag it?
**A:** Possibly, due to:
- No code signing certificate (costs $400+/year)
- Registry access
- File deletion capabilities

**Solution:** Add to antivirus exceptions or whitelist.

---

## 💻 Usage

### Q: How do I uninstall a program?
**A:** Multiple ways:
1. Select program → Click **Uninstall** button
2. Select program → Press **Delete** key
3. Right-click program → **Uninstall**
4. Double-click program

Full guide: [User Manual](User-Manual)

### Q: What's the difference between Uninstall and Force Uninstall?
**A:** 

| Feature | Uninstall | Force Uninstall |
|---------|-----------|-----------------|
| Method | Runs official uninstaller | Deletes files + registry |
| Safety | ✅ Safe | ⚠️ Use with caution |
| When to use | Normal removal | When normal fails |
| Store apps | ✅ Works | ❌ Not available |
| Undo | Sometimes possible | ❌ Cannot undo |

### Q: Can I uninstall multiple programs at once?
**A:** Yes! Use **Batch Uninstall**:
1. Hold **Ctrl** + Click programs
2. Right-click → **Batch Uninstall**
3. Or press **Ctrl+Shift+B**

### Q: How do I search for a program?
**A:** 
- Click search box (top-right)
- Or press **Ctrl+F**
- Type program name
- List filters automatically

---

## 🏪 Microsoft Store Apps

### Q: Can M-Uninstaller remove Microsoft Store apps?
**A:** Yes! Store apps show with **(Store)** suffix and are colored **blue/cyan**.

### Q: How are Store apps different?
**A:** 
- Different uninstall method (PowerShell)
- No Force Uninstall option
- Faster removal
- No size information

### Q: Why can't I Force Uninstall Store apps?
**A:** Store apps use different technology (UWP). Force Uninstall only works for traditional desktop apps.

### Q: Some Store apps don't appear. Why?
**A:** System apps are filtered out for safety. Only user-installed Store apps show.

### Q: Can I uninstall Windows built-in apps like Calculator?
**A:** Some can be removed, some can't. System-critical apps are hidden.

---

## 📊 Program Information

### Q: Why some programs show "Unknown" size?
**A:** Not all programs store size information in registry. This is normal.

### Q: Why some install dates are "Unknown"?
**A:** Some programs don't record installation date in registry.

### Q: What does the blue/cyan color mean?
**A:** Blue (Light mode) or Cyan (Dark mode) indicates **Microsoft Store app**.

### Q: Why is the same program listed twice?
**A:** Possible reasons:
- Different versions (32-bit and 64-bit)
- Multiple editions
- Updates listed separately

Solution: Check version and publisher carefully.

---

## 🌙 Features

### Q: How do I enable Dark Mode?
**A:** 
- Click **🌙 Dark Mode** button (top-right)
- Or press **Ctrl+D**
- Setting saves automatically

### Q: Does Dark Mode persist after restart?
**A:** Yes, setting saves to `%APPDATA%\M-Uninstaller\settings.txt`

### Q: Can I customize colors?
**A:** Not in v1.0. Only Light/Dark toggle available.

### Q: Can I export the program list?
**A:** Not in v1.0. Planned for future version.

### Q: Does it keep uninstall history?
**A:** Not in v1.0. Coming in v2.0.

---

## ⚡ Performance

### Q: Why is it slow to load?
**A:** First load scans:
- Registry (desktop apps)
- PowerShell (Store apps)

Typically takes **5-10 seconds**. Subsequent refreshes are faster.

### Q: Why does it use high CPU initially?
**A:** Normal during program list loading. CPU usage drops after scan completes.

### Q: Can I speed up loading?
**A:** Not much. Loading time depends on:
- Number of installed programs
- Registry size
- Hard drive speed (SSD is faster)

---

## 🔧 Troubleshooting

### Q: Program list is empty. What to do?
**A:** 
1. Press **F5** to refresh
2. Ensure running as **Administrator**
3. Check if User Account Control (UAC) is enabled
4. Restart M-Uninstaller

### Q: "Access Denied" error appears. Why?
**A:** 
- Not running with admin rights
- Right-click M-Uninstaller → **"Run as administrator"**

### Q: Uninstaller doesn't launch. What now?
**A:** 
- Program might be corrupted
- Try **Force Uninstall** (Right-click → Force Uninstall)

### Q: Force Uninstall doesn't delete everything. Why?
**A:** Possible causes:
- Files in use (close program completely)
- Protected system files
- Insufficient permissions

Solution: Restart PC and try again.

### Q: Can I recover a program I accidentally uninstalled?
**A:** **No.** Uninstall is permanent. Reinstall from original source.

---

## 🆚 Comparisons

### Q: How is it better than Windows Settings?
**A:** 

| Feature | Windows Settings | M-Uninstaller |
|---------|------------------|---------------|
| Desktop apps | ✅ | ✅ |
| Store apps | ✅ | ✅ |
| Combined view | ❌ | ✅ |
| Force uninstall | ❌ | ✅ |
| Batch uninstall | ❌ | ✅ |
| Search | Basic | Advanced |
| Dark mode | ✅ | ✅ |
| Keyboard shortcuts | Limited | Many |

### Q: How does it compare to Revo Uninstaller?
**A:** 

| Feature | Revo | M-Uninstaller |
|---------|------|---------------|
| Price | Free + Paid | 100% Free |
| Open source | ❌ | ✅ |
| Store apps | ❌ | ✅ |
| Leftover scanner | ✅ | ❌ (planned) |
| Batch uninstall | Paid only | ✅ Free |
| Modern UI | ❌ | ✅ |

### Q: Is it better than CCleaner?
**A:** Different purposes:
- **M-Uninstaller:** Focused on uninstalling
- **CCleaner:** Broader cleaning tool

Use both if needed!

---

## 🔄 Updates & Support

### Q: How do I update M-Uninstaller?
**A:** 
1. Download new version from [Releases](https://github.com/myselfmk061/M-Uninstaller/releases)
2. Run installer (it will upgrade)
3. Settings are preserved

### Q: Will my settings be lost after update?
**A:** No. Settings save to `%APPDATA%\M-Uninstaller\` and persist.

### Q: How often are updates released?
**A:** No fixed schedule. Check [Releases](https://github.com/myselfmk061/M-Uninstaller/releases) page.

### Q: Where do I report bugs?
**A:** [GitHub Issues](https://github.com/myselfmk061/M-Uninstaller/issues) → Click **"New Issue"**

### Q: Can I request features?
**A:** Yes! Open an issue with **"Feature Request"** label.

### Q: How can I contribute?
**A:** See [Developer Guide](Developer-Guide) for contribution guidelines.

---

## 🗂️ Technical

### Q: What programming language is it written in?
**A:** **C#** with **.NET 8.0** and **Windows Forms**

### Q: Can I see the source code?
**A:** Yes! Fully open-source: https://github.com/myselfmk061/M-Uninstaller

### Q: How does it detect programs?
**A:** 
- **Desktop apps:** Registry scan (`HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall`)
- **Store apps:** PowerShell (`Get-AppxPackage`)

### Q: Why does it need PowerShell?
**A:** To detect and remove Microsoft Store apps via `Get-AppxPackage` command.

### Q: Can I build it from source?
**A:** Yes! See [Developer Guide](Developer-Guide) for instructions.

---

## 🎨 Customization

### Q: Can I change the theme colors?
**A:** Only Light/Dark toggle in v1.0. Full customization planned for future.

### Q: Can I change keyboard shortcuts?
**A:** Not in v1.0. Shortcuts are fixed.

### Q: Can I change window size?
**A:** Yes, resize window manually. Size doesn't save on restart (v1.0).

---

## 📱 Compatibility

### Q: Does it work on tablets/touchscreens?
**A:** Yes, touch input works but keyboard shortcuts are recommended.

### Q: Can I run it from USB drive?
**A:** Yes! Use portable version. No installation needed.

### Q: Does it work on ARM processors (Surface Pro X)?
**A:** No. x64 (Intel/AMD) only in v1.0.

---

## 🌍 Localization

### Q: Is it available in other languages?
**A:** Only English in v1.0. Multi-language support planned.

### Q: Can I translate it?
**A:** Not in current version. Future versions will support translations.

---

## 💾 Data & Settings

### Q: Where are settings stored?
**A:** `C:\Users\YourName\AppData\Roaming\M-Uninstaller\settings.txt`

### Q: What data is saved?
**A:** Only theme preference (Light/Dark). Nothing else.

### Q: Can I reset settings?
**A:** Delete `settings.txt` file from AppData folder.

---

## 🔮 Future Plans

### Q: What features are coming in v2.0?
**A:** Roadmap:
- [ ] Export program list to CSV
- [ ] Uninstall history log
- [ ] Leftover files scanner
- [ ] Startup programs manager
- [ ] Multi-language support
- [ ] Custom themes

### Q: When is v2.0 releasing?
**A:** No fixed date. Follow [Releases](https://github.com/myselfmk061/M-Uninstaller/releases).

---

## 🆘 Still Have Questions?

- 📖 Read [User Manual](User-Manual)
- 🔧 Check [Troubleshooting](Troubleshooting)
- 🐛 Report bugs on [GitHub Issues](https://github.com/myselfmk061/M-Uninstaller/issues)
- 💬 Ask on [GitHub Discussions](https://github.com/myselfmk061/M-Uninstaller/discussions)

---

[← Back to Home](Home) | [Next: Troubleshooting →](Troubleshooting)