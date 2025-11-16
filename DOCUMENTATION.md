# Awesome Reverse Engineering - Documentation

## Table of Contents

- [Overview](#overview)
  - [Repository Statistics](#repository-statistics)
- [Repository Structure](#repository-structure)
- [Content Organization](#content-organization)
  - [1. Windows Platform](#1-windows-platform-windows)
    - [Portable Executable (PE)](#portable-executable-pe)
    - [Dynamic Link Libraries (DLL)](#dynamic-link-libraries-dll)
    - [Windows Security Features](#windows-security-features)
    - [Windows Tools (General)](#windows-tools-general)
    - [Windows Articles](#windows-articles)
  - [2. Linux Platform](#2-linux-platform-linux)
    - [ELF (Executable and Linkable Format)](#elf-executable-and-linkable-format)
    - [Linux Tools](#linux-tools)
  - [3. Apple Ecosystem](#3-apple-ecosystem-apple)
    - [macOS/iOS/iXxx](#macosiosixxx)
  - [4. Android Platform](#4-android-platform-android)
    - [Android Tools](#android-tools-total-600-tools)
    - [Android Articles](#android-articles)
  - [5. IDA Pro](#5-ida-pro-ida)
    - [Plugin Categories](#plugin-categories)
  - [6. Famous Tools Coverage](#6-famous-tools-coverage)
- [Related Projects](#related-projects)
- [How to Use This Repository](#how-to-use-this-repository)
  - [For Researchers](#for-researchers)
  - [For Tool Developers](#for-tool-developers)
  - [For Learners](#for-learners)
  - [Version Selection](#version-selection)
- [File Format Details](#file-format-details)
  - [Markdown Files](#markdown-files)
  - [JSON Files](#json-files-in-history)
- [Maintenance and Updates](#maintenance-and-updates)
  - [Historical Snapshots](#historical-snapshots)
  - [Current Status](#current-status)
- [Contributing](#contributing)
- [Technical Details](#technical-details)
  - [Repository Metadata](#repository-metadata)
  - [File Encodings](#file-encodings)
- [Best Practices for Using This Resource](#best-practices-for-using-this-resource)
- [Research Applications](#research-applications)
  - [Academic Research](#academic-research)
  - [Professional Security Work](#professional-security-work)
  - [Personal Learning](#personal-learning)
- [Conclusion](#conclusion)

## Overview

**awesome-reverse-engineering** is a comprehensive, curated collection of reverse engineering resources, tools, and educational materials. This repository serves as a centralized knowledge base for reverse engineering across multiple platforms and technologies.

### Repository Statistics

- **3,500+** open source tools
- **2,300+** blog posts and articles
- **Multiple platforms** covered: Windows, Linux, macOS, iOS, Android
- **Bilingual**: Full Chinese and English versions
- **Active maintenance**: Historical snapshots preserved in `/history`

## Repository Structure

```
awesome-reverse-engineering/
├── Readme.md              # Chinese version (limited content, ~3,600 lines)
├── Readme_en.md           # English version (limited content, ~3,600 lines)
├── Readme_full.md         # Chinese version (complete, ~8,600 lines)
├── Readme_full_en.md      # English version (complete, ~8,600 lines)
├── .gitignore             # Git ignore rules
└── history/               # Historical snapshots of the repository
    ├── ReverseEngineering_20191223120344.md
    ├── ReverseEngineering_20191223120344_en.md
    ├── ReverseEngineering_20191223120344_full.md
    ├── ReverseEngineering_20191223120344_full_en.md
    ├── ReverseEngineering_20191223120344.json
    ├── ReverseEngineering_20191231135612.md
    ├── ReverseEngineering_20191231135612_en.md
    ├── ReverseEngineering_20191231135612_full.md
    ├── ReverseEngineering_20191231135612_full_en.md
    └── ReverseEngineering_20191231135612.json
```

## Content Organization

### 1. Windows Platform (`#Windows`)

#### Portable Executable (PE)
- **68 Tools**: PE file analyzers, parsers, editors, and utilities
- **324 Articles**: In-depth posts about PE format, analysis techniques, and research

#### Dynamic Link Libraries (DLL)
- **DLL Injection**
  - 67 injection tools and frameworks
  - 70 articles on injection techniques and detection
- **DLL Hijacking**
  - 18 tools for identifying and exploiting DLL hijacking
  - 60 articles covering attack vectors and mitigation
- **General DLL Tools**
  - 107 additional tools for DLL manipulation
  - 16 recent articles

#### Windows Security Features
- **UAC (User Account Control)**
  - 29 tools for UAC analysis and bypass research
  - 123 articles on UAC mechanisms and security research

- **Sysmon (System Monitor)**
  - 12 tools for Sysmon configuration and analysis
  - 131 articles on logging, detection, and evasion

- **ETW (Event Tracing for Windows)**
  - 35 tools for ETW manipulation and analysis
  - 64 articles on ETW internals and security

- **AppLocker**
  - 11 tools for AppLocker testing and bypass
  - 93 articles on application whitelisting

#### Windows Tools (General)
- 213 miscellaneous Windows reverse engineering tools
- 10 .NET specific tools
- Process injection frameworks and techniques
- Code injection utilities
- Memory module loaders
- Kernel and driver analysis tools
- Registry manipulation utilities
- System call monitoring tools
- Procmon (Process Monitor) plugins

#### Windows Articles
- Data Execution Prevention (DEP): 68 articles
- Procmon usage and techniques: 5 articles
- Additional Windows security research

### 2. Linux Platform (`#Linux`)

#### ELF (Executable and Linkable Format)
- **59 Tools**: ELF parsers, analyzers, and manipulation utilities
- **102 Articles**: ELF format research, exploitation, and analysis

#### Linux Tools
- **99 Tools**: Recently added Linux reverse engineering utilities
- Coverage of:
  - Binary analysis
  - Dynamic instrumentation
  - Kernel debugging
  - System call tracing
  - Memory analysis

### 3. Apple Ecosystem (`#Apple`)

#### macOS/iOS/iXxx

##### Mach-O Format
- **28 Tools**: Mach-O file analyzers and utilities
- **24 Articles**: Mach-O format specifications and research

##### Jailbreaking
- **96 Tools**: Jailbreak utilities, tweaks, and frameworks
- **14 Articles**: Jailbreak techniques and research

##### LLDB (Low Level Debugger)
- **11 Tools**: LLDB plugins and extensions
- **17 Articles**: LLDB usage, scripting, and advanced debugging

##### Xcode
- **18 Tools**: Xcode plugins and reverse engineering aids
- **49 Articles**: Xcode internals and analysis techniques

##### General Apple Tools
- **319 Tools**: Recently added iOS/macOS reverse engineering tools

### 4. Android Platform (`#Android`)

#### Android Tools (Total: ~600+ tools)
- **183 Tools**: General Android reverse engineering tools
- **30 Xposed Framework** modules and tools
- **19 Pack/Unpack** tools for APK analysis
- **12 Hooking** frameworks and utilities
- **11 Debugging** tools
- **9 Emulator** detection and manipulation tools
- **6 IDA** plugins for Android
- **5 Obfuscation** tools and deobfuscators
- **4 HotFix** frameworks
- **34 Malware** analysis tools
- **15 Reverse Engineering** specific utilities

#### Android Articles
- 2 posts/videos on Android security and reverse engineering

### 5. IDA Pro (`#IDA`)

One of the most comprehensive sections with **extensive plugin coverage**:

#### Plugin Categories

##### General Plugins
- **97 Uncategorized** plugins
- **16 Ancient** but potentially useful plugins
- **4 Recent additions**

##### Code Analysis
- **14 Decompiler & AST** manipulation
- **7 Deobfuscation** plugins
- **3 Taint Analysis & Symbolic Execution**
- **8 String** analysis tools

##### Structure & Class Analysis
- **6 General** structure detection tools
- **8 C++ Class & Virtual Table** reconstruction

##### Signatures & Matching
- **17 General** signature and matching tools
- **3 FLIRT Signature** collections
- **2 FLIRT Signature** generators
- **11 Diff & Match** tools
- **7 Yara** integration plugins

##### Import/Export & Integration
- **13 General** import/export tools
- **5 Ghidra** integration
- **3 BinNavi** sync
- **3 Binary Ninja** integration
- **2 Radare2** sync
- **4 Frida** integration
- **2 Intel Pin** integration

##### Platform-Specific
- **7 Android** plugins
- **9 ELF** analysis
- **5 Apple/macOS** (general)
- **3 Kernel Cache**
- **3 Mach-O**
- **3 Swift**

##### Target-Specific
- **26 General** target-specific plugins
- **2 GoLang**
- **4 Windows Driver**
- **4 PS3/PS4**
- **33 Loaders & Processors**
- **4 PDB** handling
- **2 Flash/SWF**
- **4 Malware Family** specific
- **1 CTF** related

##### Debugging & Dynamic Analysis
- **10 General** debugging tools
- **10 DBI Data** importers
- **4 Debugger Data** handlers
- **9 Sync with Debugger**

##### UI & Navigation
- **15 General** UI enhancements
- **9 GUI Enhancement** plugins
- **3 Graph** visualization
- **3 Search** improvements

##### Other Categories
- **6 IDB** manipulation
- **5 Collaborative RE**
- **9 Skin & Theme**
- **4 Firmware & Embedded**
- **6 Instruction Reference & Docs**
- **5 Microcode** manipulation
- **6 Emulator** integration
- **7 Vulnerability** research
- **2 ROP** gadget finders
- **7 Patching** tools
- **4 Part of Other Tools**

##### IDAPython
- **8 General** IDAPython resources
- **1 Cheatsheet**
- **9 Script Writing** aids
- **3 Qt** integration
- **3 Console/GUI** helpers
- **2 Templates**
- **2 Other Language** bindings

##### Function Analysis
- **4 General** function tools
- **6 Rename/Prefix/Tag** utilities
- **5 Navigation/Search**
- **2 Demangling** tools

### 6. Famous Tools Coverage

The repository includes extensive resources for major reverse engineering tools:

- **IDA Pro** (dedicated section as shown above)
- **Ghidra** (tools and integration)
- **x64dbg** (debugger resources)
- **OllyDbg** (classic debugger tools)
- **WinDBG** (Windows debugging)
- **Cuckoo Sandbox** (malware analysis)
- **Radare2** (open source RE framework)
- **Binary Ninja** (commercial RE platform)
- **DynamoRIO** (dynamic instrumentation)
- **Intel Pin** (binary instrumentation)
- **Frida** (dynamic instrumentation toolkit)
- **QEMU** (emulation)

## Related Projects

This repository is part of a larger security research collection:

1. **[sec-tool-list](https://github.com/alphaSeclab/sec-tool-list)** (18K+ tools)
   - Comprehensive open source security tool collection
   - Available in Markdown and JSON formats

2. **[awesome-network-stuff](https://github.com/alphaSeclab/awesome-network-stuff)**
   - Network security and analysis resources
   - Proxy, VPN, tunneling, protocol analysis
   - Network attacks and diagnostics

3. **[awesome-cyber-security](https://github.com/alphaSeclab/awesome-cyber-security)**
   - Offensive security resources
   - Vulnerability research, penetration testing
   - Metasploit, Burp Suite, Kali Linux
   - OSINT, social engineering, post-exploitation

4. **[awesome-rat](https://github.com/alphaSeclab/awesome-rat)**
   - Remote Access Tool resources
   - Open source RATs and malware analysis reports

5. **[awesome-webshell](https://github.com/alphaSeclab/awesome-webshell)**
   - Webshell tools and analysis (150 projects, 200 articles)

6. **[awesome-forensics](https://github.com/alphaSeclab/awesome-forensics)**
   - Digital forensics tools (300+ tools, 600+ articles)

## How to Use This Repository

### For Researchers
1. **Browse by Platform**: Navigate to your target platform (Windows/Linux/macOS/Android)
2. **Explore by Topic**: Find specific topics like DLL injection, ELF analysis, or Mach-O parsing
3. **Read Articles**: Each section includes curated articles for learning
4. **Find Tools**: Discover tools for your specific reverse engineering needs

### For Tool Developers
1. **Check Existing Tools**: Avoid duplicating existing work
2. **Identify Gaps**: Find areas where new tools are needed
3. **Integration Ideas**: See how tools integrate with popular platforms (IDA, Ghidra, etc.)

### For Learners
1. **Start with Articles**: Read the curated articles in your area of interest
2. **Practice with Tools**: Try the recommended tools for hands-on experience
3. **Follow the Structure**: Use the organization to build knowledge systematically

### Version Selection

#### Limited Version (Readme.md / Readme_en.md)
- **When to use**: Quick reference, overview, most popular tools
- **Size**: ~3,600 lines
- **Best for**: Getting started, mobile viewing, quick lookups

#### Full Version (Readme_full.md / Readme_full_en.md)
- **When to use**: Comprehensive research, deep diving
- **Size**: ~8,600 lines
- **Best for**: Exhaustive research, finding niche tools, academic work

## File Format Details

### Markdown Files
- **Structured with headers**: Easy navigation with table of contents
- **Link-based organization**: Click to jump to specific sections
- **Tool listings**: Include GitHub links, descriptions, and categorization
- **Article listings**: Include publication links and topics

### JSON Files (in history/)
- **Structured data**: Machine-readable format
- **Historical snapshots**: Preserved data from specific dates
- **Size**: ~2.3-2.4 MB per snapshot
- **Use cases**: Data analysis, automated processing, archival

## Maintenance and Updates

### Historical Snapshots
The `/history` directory contains snapshots from:
- **2019-12-23**: Earlier version with ~2,300 tools
- **2019-12-31**: Updated version

These snapshots allow:
- Tracking repository growth over time
- Accessing older tool versions
- Research on reverse engineering tool evolution

### Current Status
- **Regular updates**: New tools and articles added continuously
- **Community contributions**: Open to pull requests and suggestions
- **Quality curation**: Tools and articles are vetted before inclusion

## Contributing

While specific contribution guidelines aren't in this directory, typical contributions include:

1. **New Tools**: Submit tools with descriptions and GitHub links
2. **Articles**: Share quality blog posts, papers, or tutorials
3. **Categorization**: Help organize uncategorized items
4. **Corrections**: Fix broken links or outdated information
5. **Translations**: Improve Chinese/English translations

## Technical Details

### Repository Metadata
- **Primary Language**: Markdown (documentation)
- **No Code**: This is a resource collection, not a software project
- **License**: Not specified in current files
- **Platform**: GitHub-hosted

### File Encodings
- UTF-8 encoding for international character support
- Compatible with all major markdown viewers
- GitHub-flavored Markdown syntax

## Best Practices for Using This Resource

1. **Start Broad, Then Narrow**
   - Begin with platform-level browsing
   - Drill down to specific categories
   - Focus on tools matching your needs

2. **Cross-Reference**
   - Check both tools and articles sections
   - Look at related categories
   - Explore integration possibilities

3. **Stay Updated**
   - Check "Recent Add" sections for latest tools
   - Star the repository for updates
   - Review historical changes

4. **Verify Tools**
   - Always check tool repositories before use
   - Review code for security concerns
   - Test in isolated environments first

## Research Applications

This repository supports:

### Academic Research
- Literature review for reverse engineering papers
- Tool comparison studies
- Security research methodology

### Professional Security Work
- Malware analysis toolkit selection
- Penetration testing tool discovery
- Security audit preparation

### Personal Learning
- Structured learning paths
- Hands-on practice with tools
- Community-validated resources

## Conclusion

The **awesome-reverse-engineering** repository is an invaluable resource for anyone involved in reverse engineering, security research, or software analysis. With over 3,500 tools and 2,300 articles carefully organized by platform and category, it serves as both a comprehensive reference and a practical toolkit for professionals and learners alike.

The bilingual nature (Chinese/English) and multiple version formats (limited/full) make it accessible to a global audience with varying needs for depth and detail.

---

**Last Updated**: Based on repository state as of latest commit
**Maintained by**: alphaSeclab
**Repository**: https://github.com/alphaSeclab/awesome-reverse-engineering
