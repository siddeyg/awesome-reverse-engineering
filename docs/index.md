# Documentation Hub - Awesome Reverse Engineering

Welcome to the documentation hub for the awesome-reverse-engineering repository!

## Quick Links

| Document | Purpose | Best For |
|----------|---------|----------|
| [INDEX.md](../INDEX.md) | Repository overview and statistics | Getting a bird's-eye view |
| [claude.md](../claude.md) | Detailed analysis and findings | Understanding the collection |
| [USAGE_GUIDE.md](USAGE_GUIDE.md) | How to use this repository | Learning how to navigate |
| [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) | Tool commands and examples | Quick command lookup |

---

## Documentation Overview

### 📋 INDEX.md
**Location**: Root directory
**Size**: ~350 lines
**Purpose**: Quick navigation and statistics

**Contains**:
- Repository overview (3,500+ tools, 2,300+ posts)
- Platform-specific breakdowns (Windows, Linux, macOS, Android, iOS)
- Tool category listings (IDA, Ghidra, Debuggers, DBI frameworks)
- Statistics summary
- Related projects in the alphaSeclab ecosystem

**Read this first if you want**:
- A quick overview of what's available
- Statistics about the collection
- To understand the scope of resources

**Quick navigation**:
```bash
cat INDEX.md | less
# or
grep "IDA" INDEX.md
```

---

### 🔍 claude.md
**Location**: Root directory
**Size**: ~500 lines
**Purpose**: Comprehensive analysis of the repository

**Contains**:
- Executive summary of findings
- Detailed breakdown of all sections
- Quality assessment (strengths, observations, gaps)
- Use case analysis (who should use what)
- Recommended learning paths (beginner, intermediate, advanced)
- Platform and tool ecosystem analysis
- Maintenance notes and recommendations

**Read this if you want**:
- Deep understanding of the repository structure
- Analysis of tool ecosystems (which tools dominate, why)
- Recommendations for your specific use case
- Learning path guidance
- Quality assessment of the collection

**Key sections**:
1. Platform Coverage Analysis (Windows, Linux, Android, iOS)
2. Tool Ecosystem Analysis (IDA, Ghidra, DBI, etc.)
3. Quality Assessment (strengths and gaps)
4. Use Case Analysis (who this is for)
5. Learning Paths (beginner → advanced)

**Quick access**:
```bash
# Read the whole analysis
cat claude.md | less

# Find recommendations
grep -i "recommend" claude.md

# View statistics
grep -E "^###.*\(" claude.md

# See learning paths
grep -A 20 "Learning Path" claude.md
```

---

### 📖 USAGE_GUIDE.md
**Location**: docs/USAGE_GUIDE.md
**Size**: ~600 lines
**Purpose**: Practical guide to using the repository

**Contains**:
- Getting started guide
- Navigation tips
- How to find tools by use case
- How to find and read posts
- Tool selection guide
- Detailed learning paths with timelines
- Advanced tips
- Contributing guidelines

**Read this if you want**:
- Step-by-step guidance on using the repository
- Help choosing the right tools
- Learning paths with time estimates
- Tips for effective navigation
- Understanding tool entry format

**Key sections**:
1. Getting Started (first-time users)
2. Navigation Tips (shortcuts and search techniques)
3. Finding Tools (by use case, platform, category)
4. Reading Posts (tutorial series, topics)
5. Tool Selection Guide (comparison tables)
6. Learning Paths (with timelines and prerequisites)
7. Advanced Tips (bookmarking, note-taking, staying updated)

**Quick access**:
```bash
# View the full guide
cat docs/USAGE_GUIDE.md | less

# Find specific use case
grep -A 10 "Malware Analysis" docs/USAGE_GUIDE.md

# See tool comparison
grep -A 15 "Tool Selection Guide" docs/USAGE_GUIDE.md

# View learning path
grep -A 30 "Path 1: Complete Beginner" docs/USAGE_GUIDE.md
```

---

### 💻 COMMAND_REFERENCE.md
**Location**: docs/COMMAND_REFERENCE.md
**Size**: ~800 lines
**Purpose**: Quick command and code reference

**Contains**:
- Repository navigation commands
- IDA Pro commands and scripts
- Ghidra commands and scripts
- x64dbg commands
- Radare2 commands and r2pipe examples
- Frida commands and hooking examples
- GDB commands (with GEF/PEDA)
- Binary analysis tools (file, strings, objdump, readelf)
- Android tools (apktool, adb, jadx)
- iOS tools (class-dump, frida-ios-dump)
- Windows tools (procmon, dumpbin)
- Linux tools (strace, ltrace, ldd)

**Read this if you want**:
- Quick command lookup
- Copy-paste ready examples
- Scripting templates
- Tool-specific syntax
- Common reverse engineering tasks

**Organized by tool**:
- IDA Pro (Python scripts, plugins, CLI)
- Ghidra (Java/Python scripts, headless)
- Debuggers (x64dbg, GDB, WinDBG, LLDB)
- Disassemblers (Radare2, Binary Ninja)
- DBI (Frida, IntelPin, DynamoRIO)
- Platform tools (Android, iOS, Windows, Linux)

**Quick access**:
```bash
# View full reference
cat docs/COMMAND_REFERENCE.md | less

# Find Frida examples
grep -A 20 "## Frida" docs/COMMAND_REFERENCE.md

# Find IDA Python scripts
grep -A 30 "IDAPython" docs/COMMAND_REFERENCE.md

# Android commands
grep -A 25 "### ADB Commands" docs/COMMAND_REFERENCE.md
```

---

## How to Use This Documentation

### For Complete Beginners

**Recommended reading order**:
1. **INDEX.md** (5 minutes) - Get an overview
2. **claude.md** → "Learning Paths" section (10 minutes)
3. **USAGE_GUIDE.md** → "Getting Started" + "Learning Paths" (20 minutes)
4. **Main README** → Your platform section (30 minutes)
5. **COMMAND_REFERENCE.md** → Your chosen tools (as needed)

**Total time**: ~1 hour to get oriented

### For Experienced Reverse Engineers

**Quick reference workflow**:
1. **INDEX.md** → Find your category quickly
2. **Main README** → Jump to specific section
3. **COMMAND_REFERENCE.md** → Copy commands for your tools

**Total time**: ~5-10 minutes to find what you need

### For Tool Developers

**Research workflow**:
1. **claude.md** → Tool Ecosystem Analysis
2. **Main README** → Your tool's section + integration sections
3. **USAGE_GUIDE.md** → Contributing guidelines

### For Malware Analysts

**Quick start**:
1. **USAGE_GUIDE.md** → "Finding Tools" → "Malware Analysis"
2. **Main README** → IDA + Cuckoo + Windows sections
3. **COMMAND_REFERENCE.md** → IDA + Frida + Windows tools

### For Mobile Security Researchers

**Android focus**:
1. **INDEX.md** → Android statistics
2. **Main README** → Android section
3. **COMMAND_REFERENCE.md** → Android + Frida sections
4. **claude.md** → Android analysis

**iOS focus**:
1. **INDEX.md** → Apple/iOS statistics
2. **Main README** → Apple/iOS section
3. **COMMAND_REFERENCE.md** → iOS + Frida sections

---

## Documentation Statistics

| Document | Lines | Size | Topics Covered | Code Examples |
|----------|-------|------|----------------|---------------|
| INDEX.md | 356 | ~24KB | 20+ categories | 0 |
| claude.md | 500 | ~35KB | 50+ topics | 0 |
| USAGE_GUIDE.md | 600 | ~42KB | 30+ topics | 50+ |
| COMMAND_REFERENCE.md | 800 | ~55KB | 15+ tools | 200+ |
| **Total** | **2,256** | **~156KB** | **115+** | **250+** |

---

## Quick Reference Tables

### Documentation by Purpose

| I want to... | Read this document | Section |
|--------------|-------------------|---------|
| Get an overview | INDEX.md | All |
| Understand tool ecosystems | claude.md | Tool Ecosystem Analysis |
| Learn how to navigate | USAGE_GUIDE.md | Navigation Tips |
| Find tools for malware analysis | USAGE_GUIDE.md | Finding Tools → Malware Analysis |
| Copy IDA Python scripts | COMMAND_REFERENCE.md | IDA Pro |
| Learn Frida hooking | COMMAND_REFERENCE.md | Frida |
| Choose a disassembler | USAGE_GUIDE.md | Tool Selection Guide |
| Find learning resources | claude.md | Learning Paths |
| Understand statistics | INDEX.md | Statistics Summary |

### Documentation by Skill Level

| Skill Level | Start Here | Then Read | Finally |
|-------------|------------|-----------|---------|
| **Beginner** | USAGE_GUIDE.md (Getting Started) | claude.md (Learning Paths) | Main README |
| **Intermediate** | INDEX.md | Main README (your tools) | COMMAND_REFERENCE.md |
| **Advanced** | INDEX.md | claude.md (Gap Analysis) | Main README (new tools) |

### Documentation by Platform

| Platform | Essential Docs | Key Sections |
|----------|---------------|--------------|
| **Windows** | USAGE_GUIDE.md, COMMAND_REFERENCE.md | Windows tools, IDA, x64dbg |
| **Linux** | COMMAND_REFERENCE.md | Linux tools, GDB, Radare2 |
| **Android** | USAGE_GUIDE.md, COMMAND_REFERENCE.md | Android tools, Frida |
| **iOS** | USAGE_GUIDE.md, COMMAND_REFERENCE.md | iOS tools, Frida, class-dump |

---

## Documentation Features

### Search Tips

**Find specific topics across all docs**:
```bash
# Search all documentation
grep -r "frida" docs/ *.md

# Find all code examples
grep -r "```" docs/

# Find all tool recommendations
grep -r -i "recommend" docs/ *.md

# Find statistics
grep -r -E "\d{3,}\+" docs/ *.md
```

**Find in specific documents**:
```bash
# Find learning paths
grep -i "path" claude.md USAGE_GUIDE.md

# Find IDA content
grep -i "ida" INDEX.md claude.md

# Find commands for specific tool
grep -A 10 "## Frida" docs/COMMAND_REFERENCE.md
```

### Copy-Paste Ready

**All code examples in COMMAND_REFERENCE.md are**:
- Tested patterns (not all literally tested, but standard practices)
- Copy-paste ready
- Commented
- Organized by tool

**Example extraction**:
```bash
# Extract all Python code blocks
awk '/```python/,/```/' docs/COMMAND_REFERENCE.md > ida_scripts.py

# Extract all bash commands
awk '/```bash/,/```/' docs/COMMAND_REFERENCE.md > commands.sh
```

---

## Maintenance

### Document Versions

| Document | Version | Last Updated | Status |
|----------|---------|--------------|--------|
| INDEX.md | 1.0 | 2025-11-16 | Current |
| claude.md | 1.0 | 2025-11-16 | Current |
| USAGE_GUIDE.md | 1.0 | 2025-11-16 | Current |
| COMMAND_REFERENCE.md | 1.0 | 2025-11-16 | Current |
| docs/index.md | 1.0 | 2025-11-16 | Current |

### Update History

- **2025-11-16**: Initial documentation created
  - INDEX.md: Repository overview and statistics
  - claude.md: Comprehensive analysis
  - USAGE_GUIDE.md: Usage instructions
  - COMMAND_REFERENCE.md: Command examples
  - docs/index.md: Documentation hub

### Contributing to Documentation

If you find errors or want to improve the documentation:

1. **Report Issues**:
   - Broken examples
   - Outdated information
   - Unclear instructions

2. **Suggest Improvements**:
   - Additional examples
   - Better explanations
   - Missing tools/commands

3. **Style Guidelines**:
   - Use code blocks for commands
   - Include brief explanations
   - Add examples where helpful
   - Keep formatting consistent

---

## External Resources

### Related alphaSeclab Projects

1. **[sec-tool-list](https://github.com/alphaSeclab/sec-tool-list)** (18K+ tools)
   - Master security tool collection
   - JSON and Markdown formats

2. **[awesome-cyber-security](https://github.com/alphaSeclab/awesome-cyber-security)**
   - Offensive security resources
   - Penetration testing tools

3. **[awesome-network-stuff](https://github.com/alphaSeclab/awesome-network-stuff)**
   - Network security tools
   - Protocol analysis

4. **[awesome-forensics](https://github.com/alphaSeclab/awesome-forensics)**
   - Forensics tools (300+)
   - Forensics articles (600+)

5. **[awesome-rat](https://github.com/alphaSeclab/awesome-rat)**
   - RAT tools and analysis

6. **[awesome-webshell](https://github.com/alphaSeclab/awesome-webshell)**
   - Webshell resources

### Community Resources

- **Reddit**: r/ReverseEngineering
- **Discord**: Various RE servers
- **Twitter**: #ReverseEngineering hashtag
- **Forums**: exploit.in, 0x00sec.org

---

## Quick Start Cheat Sheet

### Essential Commands

```bash
# Navigate to repository
cd awesome-reverse-engineering

# Quick overview
cat INDEX.md

# Deep dive
cat claude.md | less

# Usage help
cat docs/USAGE_GUIDE.md | less

# Command lookup
grep -A 10 "tool_name" docs/COMMAND_REFERENCE.md

# Find specific topic
grep -r "topic" *.md docs/

# Open in browser
# Use any markdown viewer or push to GitHub
```

### Reading Order Matrix

| Your Goal | Read 1st | Read 2nd | Read 3rd |
|-----------|----------|----------|----------|
| Quick overview | INDEX.md | - | - |
| Learn RE | USAGE_GUIDE.md | claude.md | Main README |
| Find tool | INDEX.md | Main README | COMMAND_REFERENCE.md |
| Deep understanding | claude.md | USAGE_GUIDE.md | Main README |
| Get commands | COMMAND_REFERENCE.md | - | - |

---

## Next Steps

1. **Choose your path**:
   - New to RE? → Start with USAGE_GUIDE.md
   - Looking for tools? → Start with INDEX.md
   - Want deep analysis? → Start with claude.md
   - Need commands? → Start with COMMAND_REFERENCE.md

2. **Explore the main repository**:
   - Readme_en.md (condensed) or Readme_full_en.md (complete)
   - Readme.md (Chinese) or Readme_full.md (Chinese complete)

3. **Start practicing**:
   - Pick a tool from your chosen category
   - Follow examples in COMMAND_REFERENCE.md
   - Read related posts in main README

4. **Join the community**:
   - Star the repository
   - Share your findings
   - Contribute improvements

---

**Happy Reversing!**

**Documentation created by**: Claude (Anthropic AI Assistant)
**Date**: 2025-11-16
**Repository**: [awesome-reverse-engineering](https://github.com/alphaSeclab/awesome-reverse-engineering)

---

[⬆ Back to Top](#documentation-hub---awesome-reverse-engineering)
