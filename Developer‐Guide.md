# 👨‍💻 Developer Guide

Complete guide for developers who want to build, modify, or contribute to M-Uninstaller.

---

## 📋 Table of Contents

1. [Getting Started](#getting-started)
2. [Project Structure](#project-structure)
3. [Architecture](#architecture)
4. [Building from Source](#building-from-source)
5. [Code Standards](#code-standards)
6. [Contributing](#contributing)
7. [Testing](#testing)
8. [Release Process](#release-process)

---

## 🚀 Getting Started

### Prerequisites

| Software | Version | Download |
|----------|---------|----------|
| **Visual Studio** | 2022 | https://visualstudio.microsoft.com |
| **.NET SDK** | 8.0+ | https://dotnet.microsoft.com/download |
| **Git** | Latest | https://git-scm.com |
| **Windows** | 10/11 | - |

### Visual Studio Workloads

Install these during setup:
- ✅ **.NET desktop development**
- ✅ **Desktop development with C++** (optional)

---

## 📁 Project Structure
M-Uninstaller/
│
├── 📁 Properties/
│ └── AssemblyInfo.cs # Assembly metadata
│
├── 📄 Form1.cs # Main window logic
├── 📄 Form1.Designer.cs # UI controls (auto-generated)
├── 📄 Form1.resx # Resources (auto-generated)
│
├── 📄 PreviewForm.cs # Force uninstall preview
├── 📄 ProgressForm.cs # Progress bar dialog
├── 📄 SoftwareInfo.cs # Data model class
├── 📄 Program.cs # Application entry point
│
├── 🔧 M-Uninstaller.csproj # Project file
├── 📝 app.manifest # UAC permissions
├── 🎨 app.ico # Application icon
│
├── 📄 README.md # Project documentation
├── 📄 LICENSE # MIT License
└── 📄 .gitignore # Git ignore rules




---

## 🏗️ Architecture

### Component Overview
┌─────────────────────────────────────────┐
│ Form1 (Main Window) │
│ ┌───────────────────────────────────┐ │
│ │ ListView (Program List) │ │
│ │ - Desktop Apps (Registry) │ │
│ │ - Store Apps (PowerShell) │ │
│ └───────────────────────────────────┘ │
│ │
│ ┌────────────┐ ┌─────────────────┐ │
│ │ SearchBox │ │ Details Panel │ │
│ └────────────┘ └─────────────────┘ │
│ │
│ ┌────────────────────────────────────┐ │
│ │ Status Bar (Count, Selection) │ │
│ └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
│ │
▼ ▼
┌──────────────┐ ┌──────────────┐
│ PreviewForm │ │ ProgressForm │
│ (Preview) │ │ (Progress) │
└──────────────┘ └──────────────┘




### Data Flow
Application Start
│
▼
Load Programs
├─► Registry Scan (Desktop Apps)
└─► PowerShell Scan (Store Apps)
│
▼
Display in ListView
│
▼
User Action
├─► Normal Uninstall → Launch Uninstaller
├─► Force Uninstall → Preview → Progress → Delete
└─► Batch Uninstall → Loop Uninstallers




---

## 🔨 Building from Source

### Step 1: Clone Repository

**Using Git:**
```bash
git clone https://github.com/myselfmk061/M-Uninstaller.git
cd M-Uninstaller
Or download ZIP:



GitHub → Code → Download ZIP
Extract to folder
Step 2: Open Solution
Method A: Double-click



M-Uninstaller.sln
Method B: Visual Studio



File → Open → Project/Solution
Navigate to M-Uninstaller.sln
Step 3: Restore Packages
Visual Studio does this automatically. If not:

Bash

dotnet restore
Or:



Solution Explorer → Right-click Solution → Restore NuGet Packages
Step 4: Build
Debug build:



Press F5 (Build + Run)
Or Ctrl+Shift+B (Build only)
Release build:



1. Top toolbar → Change "Debug" to "Release"
2. Press Ctrl+Shift+B
3. Output: bin\Release\net8.0-windows\M-Uninstaller.exe
Step 5: Run
From Visual Studio:



Press F5
From Explorer:



Navigate to: bin\Debug\net8.0-windows\
Right-click M-Uninstaller.exe → Run as administrator
📐 Code Standards
Naming Conventions
csharp

// Classes: PascalCase
public class SoftwareInfo { }

// Methods: PascalCase
private void LoadAllSoftware() { }

// Variables: camelCase
private List<SoftwareInfo> allSoftware;

// Constants: UPPER_SNAKE_CASE
private const int MAX_RETRY_COUNT = 3;

// Private fields: camelCase with underscore (optional)
private bool _isDarkMode;

// UI Controls: PascalCase with prefix
Button btnRefresh;
ListView listViewPrograms;
TextBox txtSearch;
Code Comments
csharp

// Single-line comments for simple explanations
// Use for inline documentation

/// <summary>
/// Multi-line XML comments for methods
/// Describe what method does
/// </summary>
/// <param name="software">Program to uninstall</param>
/// <returns>True if successful</returns>
private bool UninstallProgram(SoftwareInfo software)
{
    // Implementation
}

// Section headers
// ============================================
// SECTION NAME
// ============================================
Code Formatting
csharp

// Use 4 spaces for indentation (not tabs)
// Opening braces on new line
if (condition)
{
    DoSomething();
}

// Single-line can be compact
if (isValid) return true;

// Use var when type is obvious
var software = new SoftwareInfo();

// Explicit type when not obvious
SoftwareInfo software = GetSoftware();
🎯 Key Components Explained
1. SoftwareInfo Class
Purpose: Data model for each program

csharp

public class SoftwareInfo
{
    public string Name { get; set; }           // Program name
    public string Version { get; set; }        // Version number
    public string Publisher { get; set; }      // Company/developer
    public string InstallDate { get; set; }    // Install date
    public string InstallLocation { get; set; } // Folder path
    public string UninstallString { get; set; } // Uninstall command
    public long Size { get; set; }             // Disk space (bytes)
    public string RegistryKey { get; set; }    // Registry path
    
    // Format size for display
    public string GetFormattedSize() { }
}
2. LoadAllSoftware()
Purpose: Main method to scan and load programs

csharp

private void LoadAllSoftware()
{
    // 1. Clear existing data
    allSoftware.Clear();
    
    // 2. Load desktop apps from registry
    LoadFromRegistry(Registry.LocalMachine, path1);
    LoadFromRegistry(Registry.LocalMachine, path2);
    LoadFromRegistry(Registry.CurrentUser, path3);
    
    // 3. Load Store apps via PowerShell
    LoadMicrosoftStoreApps();
    
    // 4. Sort and display
    allSoftware = allSoftware.OrderBy(s => s.Name).ToList();
    DisplaySoftware();
}
3. UninstallProgram()
Purpose: Launch program's uninstaller

csharp

private void UninstallProgram(SoftwareInfo software)
{
    // Check if Store app
    if (software.RegistryKey == "Microsoft Store App")
    {
        // PowerShell removal
        RunPowerShellCommand(software.UninstallString);
    }
    else
    {
        // Launch desktop app uninstaller
        Process.Start(software.UninstallString);
    }
}
4. PerformForceUninstall()
Purpose: Manual removal (files + registry)

csharp

private void PerformForceUninstall(SoftwareInfo software)
{
    // 1. Show preview of what will be deleted
    PreviewForm preview = new PreviewForm(software);
    if (preview.ShowDialog() != DialogResult.OK)
        return;
    
    // 2. Show progress window
    ProgressForm progress = new ProgressForm();
    progress.Show();
    
    // 3. Delete registry entry
    DeleteRegistryEntry(software.RegistryKey);
    
    // 4. Delete install folder
    Directory.Delete(software.InstallLocation, true);
    
    // 5. Close progress and refresh
    progress.Close();
    LoadAllSoftware();
}
🤝 Contributing
Contribution Workflow


1. Fork repository on GitHub
2. Clone your fork locally
3. Create feature branch
4. Make changes
5. Commit with clear messages
6. Push to your fork
7. Create Pull Request
Step-by-Step
1. Fork Repository:



GitHub → myselfmk061/M-Uninstaller → Fork button
2. Clone:

Bash

git clone https://github.com/YOUR-USERNAME/M-Uninstaller.git
cd M-Uninstaller
3. Create Branch:

Bash

git checkout -b feature/my-awesome-feature
4. Make Changes:



Edit code in Visual Studio
Test thoroughly
5. Commit:

Bash

git add .
git commit -m "Add: Feature description

- Detail 1
- Detail 2
- Fixes #IssueNumber"
6. Push:

Bash

git push origin feature/my-awesome-feature
7. Pull Request:



GitHub → Your fork → "Compare & pull request"
Fill description
Submit
Commit Message Format


Type: Short description (50 chars max)

Detailed explanation (if needed)
- Bullet points for changes
- Reference issues: Fixes #123

Examples:
- Add: Export to CSV feature
- Fix: Dark mode not saving bug
- Update: README installation steps
- Refactor: LoadFromRegistry method
Code Review Process
Automated checks run (build, tests)
Maintainer reviews code
Feedback given (if needed)
Changes made (if requested)
Approved & merged
🧪 Testing
Manual Testing Checklist
Before submitting PR, test:

 Load Programs

 Desktop apps load
 Store apps load
 Duplicates filtered
 Search

 Name search works
 Publisher search works
 Clear search works
 Uninstall

 Normal uninstall launches
 Store app uninstall works
 Error handling works
 Force Uninstall

 Preview shows files
 Progress displays
 Files deleted
 Registry removed
 Batch Uninstall

 Multiple programs uninstall
 Can cancel mid-batch
 Summary accurate
 Dark Mode

 Toggle works
 Colors change
 Settings save
 Keyboard Shortcuts

 All shortcuts work
 F1 help shows
Test on Multiple Scenarios


✅ Fresh Windows install
✅ 50+ programs installed
✅ 200+ programs installed
✅ No Store apps
✅ Many Store apps
✅ Low disk space
✅ Slow HDD
✅ High DPI display (4K)
🚀 Release Process
Version Numbering
Follow Semantic Versioning (SemVer):



MAJOR.MINOR.PATCH

Examples:
1.0.0 - Initial release
1.1.0 - New feature added
1.1.1 - Bug fix
2.0.0 - Breaking changes
Preparing Release
1. Update Version:

Edit M-Uninstaller.csproj:

XML

<AssemblyVersion>1.1.0.0</AssemblyVersion>
<FileVersion>1.1.0.0</FileVersion>
2. Update README:



## Version 1.1.0
- Add: New feature
- Fix: Bug description
3. Build Release:



Mode: Release
Platform: x64
Build (Ctrl+Shift+B)
4. Create Installer:



Use Inno Setup
Update version in script
Compile installer
Test installer
5. Test Release:



Clean VM install
Install via installer
Test all features
Uninstall cleanly
6. Create Git Tag:

Bash

git tag -a v1.1.0 -m "Version 1.1.0 - Feature name"
git push origin v1.1.0
7. GitHub Release:



Releases → Create new release
Tag: v1.1.0
Title: M-Uninstaller v1.1.0
Description: Changelog
Upload: M-Uninstaller_Setup_v1.1.0.exe
Publish
🛠️ Development Tips
Debugging
Breakpoints:



Click left margin → Red dot
F5 to run
Execution pauses at breakpoint
Inspect variables
Debug Output:

csharp

Debug.WriteLine($"Loaded {allSoftware.Count} programs");
View in Output window:



View → Output (Ctrl+Alt+O)
Common Issues
Issue: Changes not reflecting



Solution: Clean + Rebuild
Build → Clean Solution
Build → Rebuild Solution
Issue: NuGet packages error



Solution: Clear cache
Tools → NuGet Package Manager → Package Manager Settings
General → Clear All NuGet Cache(s)
Issue: Designer won't open



Solution: Close and reopen
Or edit Form1.Designer.cs manually
📚 Useful Resources
Documentation
[.NET 8.0 Docs](https://docs.microsoft.com/dotnet/core/)
[Windows Forms Guide](https://docs.microsoft.com/dotnet/desktop/winforms/)
[C# Language Reference](https://docs.microsoft.com/dotnet/csharp/)
Tools
[Visual Studio](https://visualstudio.microsoft.com/)
[Inno Setup](https://jrsoftware.org/isinfo.php)
[Git](https://git-scm.com/)
Community
[GitHub Discussions](https://github.com/myselfmk061/M-Uninstaller/discussions)
[GitHub Issues](https://github.com/myselfmk061/M-Uninstaller/issues)
[Stack Overflow](https://stackoverflow.com/questions/tagged/winforms)
🎓 Learning Path
Beginner Level
✅ Clone repository
✅ Build successfully
✅ Fix simple UI bugs
✅ Add tooltips
✅ Update README
Intermediate Level
✅ Add new features (export CSV)
✅ Refactor code
✅ Optimize performance
✅ Handle edge cases
Advanced Level
✅ Architecture changes
✅ Multi-threading
✅ Plugin system
✅ Internationalization
💡 Feature Ideas
Want to contribute? Implement these:

 Export program list to CSV/Excel
 Uninstall history log
 Leftover files scanner
 Startup programs manager
 System restore point creation
 Portable mode (no installation)
 Command-line interface
 Multi-language support
 Custom themes
 Program icons in list
 Size calculation for "Unknown"
 Scheduled uninstalls
 Backup before uninstall
Pick one and create PR! 🚀

📧 Contact
Maintainer: myselfmk061

Repository: https://github.com/myselfmk061/M-Uninstaller

Issues: https://github.com/myselfmk061/M-Uninstaller/issues

Discussions: https://github.com/myselfmk061/M-Uninstaller/discussions

📄 License
This project is licensed under the MIT License.

You are free to:

✅ Use commercially
✅ Modify
✅ Distribute
✅ Use privately
See [LICENSE](https://github.com/myselfmk061/M-Uninstaller/blob/main/LICENSE) file.


---

## ✅ **Step 10: Create Sidebar**

**New Page** → **Title:** `_Sidebar`

### **Content:**

```markdown
## 📚 M-Uninstaller Wiki

### 🚀 Getting Started
- [🏠 Home](Home)
- [📥 Installation](Installation)
- [📖 User Manual](User-Manual)

### 📋 Reference
- [⌨️ Keyboard Shortcuts](Keyboard-Shortcuts)
- [❓ FAQ](FAQ)
- [🔧 Troubleshooting](Troubleshooting)

### 👨‍💻 Developer
- [👨‍💻 Developer Guide](Developer-Guide)

---

### 🔗 Quick Links
- [📦 Releases](https://github.com/myselfmk061/M-Uninstaller/releases)
- [💻 Source Code](https://github.com/myselfmk061/M-Uninstaller)
- [🐛 Report Bug](https://github.com/myselfmk061/M-Uninstaller/issues)
- [💡 Request Feature](https://github.com/myselfmk061/M-Uninstaller/issues/new)

---

### 📊 Stats
![GitHub stars](https://img.shields.io/github/stars/myselfmk061/M-Uninstaller?style=social)

![GitHub forks](https://img.shields.io/github/forks/myselfmk061/M-Uninstaller?style=social)

---

**Version:** 1.0  
**Updated:** 2026

[← Back to Home]