# Awesome Reverse Engineering - Usage Guide

## Table of Contents
- [Getting Started](#getting-started)
- [Navigation Tips](#navigation-tips)
- [Finding Tools](#finding-tools)
- [Reading Posts](#reading-posts)
- [Tool Selection Guide](#tool-selection-guide)
- [Learning Paths](#learning-paths)
- [Contributing](#contributing)

---

## Getting Started

### First-Time Users

1. **Choose Your Language**:
   - English: `Readme_en.md` (condensed) or `Readme_full_en.md` (complete)
   - Chinese: `Readme.md` (condensed) or `Readme_full.md` (complete)

2. **Start with the Index**:
   - `INDEX.md` - Overview of all categories and statistics
   - `claude.md` - Detailed analysis and recommendations

3. **Pick Your Platform**:
   - Windows developers → Windows section
   - Linux developers → Linux section
   - Mobile security → Android or Apple/iOS sections
   - Multi-platform → Start with tools section

### Understanding the Repository Structure

```
Repository Organization:
├── Platform Sections (Windows, Linux, macOS, Android, iOS)
├── Tool Sections (IDA, Ghidra, x64dbg, etc.)
├── Technique Sections (DBI, Decompilers, Debuggers)
└── Educational Content (Posts, Videos, Tutorials)
```

---

## Navigation Tips

### Using the Table of Contents

Every main README file has an extensive table of contents:

```markdown
- [Windows](#2f81493de610f9b796656b269380b2de)
    - [PE](#620af0d32e6ac1f4a3e97385d4d3efc0)
        - [(68) Tools](#574db8bbaafbee72eeb30e28e2799458)
        - [(324) Post](#7e890d391fa32df27beb1377a371518b)
```

- Click section links to jump directly to content
- Numbers in parentheses show resource count
- Hash IDs allow direct linking to specific sections

### Using Browser Search

**Quick Find Techniques:**

1. **Find by Tool Name**:
   - Press `Ctrl+F` (or `Cmd+F` on Mac)
   - Search for: `frida`, `ghidra`, `ida`, etc.
   - Look for GitHub links or tool descriptions

2. **Find by Technique**:
   - Search: `injection`, `hooking`, `unpacking`, `deobfuscate`
   - Find relevant tools and posts

3. **Find by Platform**:
   - Search: `windows`, `android`, `elf`, `mach-o`, `pe`

4. **Find by Language**:
   - Search: `[Py]` for Python, `[C]` for C, `[C++]` for C++

### Understanding Tool Entries

Tools are formatted like this:

```markdown
- [**1058**Star][17d] [Py] [fireeye/flare-ida](https://github.com/fireeye/flare-ida) Multiple IDA plugins
```

Breaking it down:
- `**1058**Star` - GitHub star count (popularity indicator)
- `[17d]` - Last updated 17 days ago
- `[Py]` - Written in Python
- `[fireeye/flare-ida]` - GitHub repository link
- `Multiple IDA plugins` - Description

**Last Updated Codes:**
- `d` = days (e.g., `17d` = 17 days ago)
- `m` = months (e.g., `3m` = 3 months ago)
- `y` = years (e.g., `2y` = 2 years ago)

---

## Finding Tools

### By Use Case

#### 1. Malware Analysis
**Start here:**
- Windows → PE section (68 tools, 324 posts)
- IDA → Malware-specific plugins
- Cuckoo section (40 tools, 62 posts)
- DBI → Frida (100 tools for dynamic analysis)

**Recommended tools:**
- Cuckoo Sandbox (automated analysis)
- IDA Pro with FLARE plugins
- x64dbg (debugging)
- PE analysis tools

#### 2. Mobile App Reverse Engineering

**Android:**
- Android section → Xposed (30 tools)
- Android section → Pack & Unpack (19 tools)
- DBI → Frida (excellent mobile support)
- IDA → Android plugins (7 tools)

**iOS:**
- Apple/iOS → Jailbreak (96 tools)
- Apple/iOS → LLDB (11 tools, 17 posts)
- DBI → Frida (iOS hooking)
- IDA → Mach-O tools (3 tools)

#### 3. Binary Vulnerability Research
**Start here:**
- IDA → Vulnerability section (9 tools including ROP)
- DBI → IntelPin or Frida
- Other → angr (27 tools for symbolic execution)
- GDB section (80 tools, 102 posts)

#### 4. Game Hacking
**Start here:**
- Windows → Code Injection
- Windows → Memory Module
- x64dbg section (63 plugins)
- Other → Debug tools (116 tools)

#### 5. Kernel Debugging
**Start here:**
- Windows → Kernel & Driver (8 tools)
- WinDBG section (67 plugins, 155 posts)
- Linux → ELF section
- GDB section

### By Platform

#### Windows Users
1. Choose your disassembler:
   - IDA Pro (commercial, most powerful)
   - Ghidra (free, NSA-developed)
   - Binary Ninja (commercial, modern UI)

2. Choose your debugger:
   - x64dbg (modern, free)
   - WinDBG (kernel debugging)
   - OllyDbg (legacy, still popular)

3. Add specialized tools:
   - PE analysis tools
   - DBI framework (Frida, IntelPin, DynamoRIO)

#### Linux Users
1. Start with:
   - ELF section (59 tools, 102 posts)
   - GDB (80 tools, 102 posts)
   - Radare2 (76 plugins, 172 posts)

2. Choose disassembler:
   - Ghidra (excellent Linux support)
   - IDA Pro (if budget allows)
   - Binary Ninja

#### macOS Users
1. Start with:
   - Apple/iOS section → Mach-O (28 tools)
   - LLDB (11 tools, 17 posts)
   - XCode integration (18 tools)

2. Mobile focus:
   - Jailbreak tools (96 tools)
   - iOS security tools (319 recent additions)

---

## Reading Posts

### Post Organization

Posts are categorized by:
- Tool (e.g., "IDA Posts", "Ghidra Posts")
- Technique (e.g., "DEP", "UAC Bypass")
- Platform (e.g., "Windows", "Android")
- Topic (e.g., "Malware Analysis", "Vulnerability Research")

### Tutorial Series

**Highly Recommended Series:**

1. **IDA Pro Series**:
   - "Reversing with IDA from Scratch" (24 posts) - Beginner friendly
   - "Using IDAPython to Make Your Life Easier" (11 posts)
   - "Labeless Introduction" (6 posts)
   - "Reversing C Code with IDA" (5 posts)

2. **Ghidra Series**:
   - Script writing tutorials (5 posts)
   - Recent additions (30+ posts)

3. **General Topics**:
   - DEP (68 posts) - Data Execution Prevention
   - UAC Bypass (123 posts)
   - Sysmon (131 posts)
   - ETW (64 posts)

---

## Tool Selection Guide

### Choosing a Primary Disassembler

| Tool | Best For | Cost | Learning Curve | Community |
|------|----------|------|----------------|-----------|
| **IDA Pro** | Professional work, malware analysis | $$ | High | Largest |
| **Ghidra** | Free alternative, government/research | Free | Medium | Growing |
| **Binary Ninja** | Modern UI, API-first development | $ | Medium | Active |
| **Radare2** | Command-line, scripting, automation | Free | Very High | Large |

**Recommendation:**
- **Students/Hobbyists**: Start with Ghidra (free, powerful)
- **Professionals**: IDA Pro (industry standard)
- **Developers**: Binary Ninja (excellent API)
- **Command-line users**: Radare2

### Choosing a Debugger

| Tool | Platform | Best For | Cost |
|------|----------|----------|------|
| **x64dbg** | Windows | User-mode, malware analysis | Free |
| **WinDBG** | Windows | Kernel debugging, crash dumps | Free |
| **OllyDbg** | Windows | Legacy, simple debugging | Free |
| **GDB** | Linux/Unix | System debugging, development | Free |
| **LLDB** | macOS/iOS | Apple platforms, Swift | Free |

### Choosing a DBI Framework

| Tool | Best For | Language | Mobile Support |
|------|----------|----------|----------------|
| **Frida** | Mobile apps, cross-platform | JavaScript/Python | Excellent |
| **IntelPin** | Academic research, x86/x64 | C++ | No |
| **DynamoRIO** | Performance analysis | C | No |
| **QBDI** | Cross-platform, embedded | C/C++ | Limited |

**Recommendation:**
- **Mobile security**: Frida (100 tools, 92 posts)
- **Academic research**: IntelPin
- **Windows focus**: DynamoRIO

---

## Learning Paths

### Path 1: Complete Beginner

**Goal**: Understand reverse engineering basics

**Steps:**
1. Read platform basics:
   - Windows users → Windows PE section posts
   - Linux users → Linux ELF section posts

2. Install and learn Ghidra:
   - Free and powerful
   - Read Ghidra posts (30+ recent additions)
   - Follow tutorials

3. Practice with simple programs:
   - Reverse engineer your own programs
   - Try "crackme" challenges
   - Read CTF posts

4. Learn assembly:
   - x86/x64 for Windows/Linux
   - ARM for mobile

**Time**: 2-3 months

### Path 2: Malware Analyst

**Goal**: Analyze malware professionally

**Prerequisites**: Basic reverse engineering knowledge

**Steps:**
1. Master IDA Pro:
   - Install FLARE plugins
   - Read "Reversing with IDA from Scratch" (24 posts)
   - Practice on clean samples first

2. Learn debugging:
   - x64dbg for user-mode
   - Learn anti-debugging techniques

3. Study Cuckoo Sandbox:
   - Automated analysis (40 tools, 62 posts)
   - Dynamic analysis techniques

4. Explore DBI:
   - Frida for advanced hooking
   - Read Frida posts (92 posts)

5. Practice on real malware:
   - Read malware analysis posts
   - Study IDA malware practice posts (15 posts)

**Time**: 4-6 months

### Path 3: Mobile Security Researcher

**Goal**: Reverse engineer mobile applications

**Prerequisites**: Basic programming knowledge

**Android Path:**
1. Understand Android:
   - Read Android section introduction
   - Learn Java/Kotlin basics
   - Understand APK structure

2. Learn static analysis:
   - APK unpacking tools (19 tools)
   - Decompilers
   - IDA/Ghidra for native code

3. Master dynamic analysis:
   - Xposed Framework (30 tools)
   - Frida (excellent Android support)
   - Hooking tutorials (12 tools)

4. Bypass protections:
   - Obfuscation (5 tools)
   - Root detection
   - SSL pinning

**iOS Path:**
1. Jailbreak basics:
   - Read Jailbreak section (96 tools, 14 posts)
   - Understand iOS security model

2. Learn debugging:
   - LLDB (11 tools, 17 posts)
   - Frida for iOS

3. Reverse Mach-O:
   - Mach-O format (28 tools, 24 posts)
   - Class-dump
   - IDA/Ghidra

**Time**: 3-4 months per platform

### Path 4: Exploit Developer

**Goal**: Find and exploit vulnerabilities

**Prerequisites**: Advanced reverse engineering, C/C++ expertise

**Steps:**
1. Master vulnerability identification:
   - IDA vulnerability tools (9 tools)
   - Fuzzing tools
   - Code review techniques

2. Learn exploitation:
   - ROP gadgets (IDA ROP tools)
   - Shellcode development
   - Read UAC bypass posts (123 posts)

3. Study symbolic execution:
   - angr framework (27 tools, 4 posts)
   - Constraint solving
   - Automated exploit generation

4. Practice:
   - CTF challenges
   - Bug bounties
   - Vulnerability research posts

**Time**: 6-12 months (ongoing)

---

## Working with the Repository

### Offline Usage

**Clone the repository:**
```bash
git clone https://github.com/alphaSeclab/awesome-reverse-engineering.git
cd awesome-reverse-engineering
```

**Open in your favorite markdown viewer:**
- VS Code with Markdown Preview
- Typora
- Obsidian (for note-taking integration)
- Any web browser

### Bookmarking

**Create bookmarks for:**
- Main README (your language preference)
- Your platform section
- Your primary tool section
- Favorite tutorial series

### Note-Taking

**Recommended approach:**
1. Clone repository locally
2. Create a `notes/` folder (gitignored)
3. Link tools you've tried
4. Document your learning progress
5. Track which posts you've read

---

## Advanced Tips

### Finding Specific Functionality

Use GitHub's repository search:
1. Go to https://github.com/alphaSeclab/awesome-reverse-engineering
2. Press `/` to activate search
3. Search for specific terms

### Staying Updated

**Watch the repository:**
- Star it on GitHub
- Enable "Watching" for notifications
- Check commit history periodically

**Check related repositories:**
- awesome-cyber-security
- awesome-network-stuff
- sec-tool-list (18K+ tools)

### Tool Evaluation

**Before installing a tool:**
1. Check star count (popularity)
2. Check last update date (maintained?)
3. Read description carefully
4. Visit GitHub repository
5. Check for documentation
6. Look for known issues

**Red flags:**
- Not updated in 2+ years
- No documentation
- Very few stars (<10)
- No clear description

**Green flags:**
- Recently updated
- Good documentation
- Active issues/PR
- Multiple contributors

---

## Contributing

While this is primarily a curated collection, you can contribute:

1. **Report Issues:**
   - Broken links
   - Outdated information
   - Categorization errors

2. **Suggest Tools:**
   - Open an issue on GitHub
   - Provide tool details
   - Explain why it should be included

3. **Translate:**
   - Help with English/Chinese translations
   - Improve descriptions

4. **Share:**
   - Star the repository
   - Share with colleagues
   - Link in your blog posts

---

## Getting Help

### Resources

1. **This repository's documentation:**
   - INDEX.md - Quick reference
   - claude.md - Detailed analysis
   - COMMAND_REFERENCE.md - Quick commands

2. **Tool-specific help:**
   - Visit the tool's GitHub repository
   - Read the tool's documentation
   - Check tool-specific posts in this repo

3. **Community:**
   - Reddit: r/ReverseEngineering
   - Discord: Various RE servers
   - Twitter: Follow RE researchers

### Common Questions

**Q: Which tool should I start with?**
A: Ghidra for disassembly, x64dbg for debugging (both free)

**Q: How long to become proficient?**
A: 6-12 months for basics, years for mastery

**Q: Do I need to know assembly?**
A: Yes, it's essential. Start with x86/x64 basics.

**Q: Best resources for learning?**
A: Start with "Reversing with IDA from Scratch" series (24 posts)

**Q: Is this legal?**
A: Reverse engineering is generally legal for:
- Your own software
- Interoperability
- Security research
- Education
Check your local laws and EULAs.

---

## Next Steps

1. **Read**: `INDEX.md` for overview
2. **Study**: `claude.md` for analysis
3. **Reference**: `COMMAND_REFERENCE.md` for quick commands
4. **Explore**: Your platform/tool section
5. **Learn**: Start a tutorial series
6. **Practice**: Try tools on simple programs

Happy reversing!

---

**Last Updated**: 2025-11-16
**Version**: 1.0
**Maintained by**: Community
