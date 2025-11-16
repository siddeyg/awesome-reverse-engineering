# Awesome Reverse Engineering - Content Index

## Repository Overview

This repository is a comprehensive collection of reverse engineering resources including:
- **3,500+** open source tools
- **2,300+** blog posts and articles
- Resources organized by platform, tool, and technique
- Both Chinese and English versions available

## Quick Navigation

### Documentation Files
- `Readme.md` - Chinese version (condensed)
- `Readme_en.md` - English version (condensed)
- `Readme_full.md` - Chinese version (complete)
- `Readme_full_en.md` - English version (complete)

## Main Categories

### 1. Platform-Specific Resources

#### Windows
Comprehensive Windows reverse engineering resources including:
- **PE (Portable Executable)**: 68 tools, 324 posts
- **DLL (Dynamic Link Library)**:
  - DLL Injection: 67 tools, 70 posts
  - DLL Hijacking: 18 tools, 60 posts
  - Recent additions: 107 tools, 16 posts
- **UAC (User Access Control)**: 29 tools, 123 posts
- **Sysmon**: 12 tools, 131 posts
- **ETW (Event Tracing for Windows)**: 35 tools, 64 posts
- **AppLocker**: 11 tools, 93 posts
- **Other Windows Topics**:
  - .NET: 10 tools
  - Process Injection
  - Code Injection
  - Memory Module
  - VT & Virtualization: 6 tools
  - Kernel & Driver: 8 tools
  - Registry: 3 tools
  - System Calls: 4 tools
  - Procmon: 3 tools, 5 posts
  - DEP (Data Execution Prevention): 68 posts

#### Linux
- **ELF (Executable and Linkable Format)**: 59 tools, 102 posts
- **General Linux Tools**: 99 tools
- Posts and videos sections

#### Apple/iOS/macOS
- **Mach-O**: 28 tools, 24 posts
- **Jailbreak**: 96 tools, 14 posts
- **LLDB**: 11 tools, 17 posts
- **XCode**: 18 tools, 49 posts
- **Recent additions**: 319 tools

#### Android
- **Recent additions**: 183 tools, 319 tools
- **HotFix**: 4 tools
- **Package**: 1 tool
- **Collections**: 2 collections
- **Xposed**: 30 tools
- **Pack & Unpack**: 19 tools
- **HOOK**: 12 tools
- **Emulator**: 9 tools
- **IDA for Android**: 6 tools
- **Debug**: 11 tools
- **Malware**: 34 tools
- **Obfuscation**: 5 tools
- **Reverse Engineering**: 15 tools
- **Posts**: 2 posts

### 2. Reverse Engineering Tools

#### IDA Pro
One of the most comprehensive sections with:
- **General Plugins**: 97 tools
- **Structure & Class**: 14 tools (including C++ Class & Virtual Table support)
- **Collections**: 3 collections
- **Skin & Theme**: 9 tools
- **Firmware & Embedded Device**: 4 tools
- **Signature & Matching**:
  - General: 17 tools
  - FLIRT Signatures: 3 collections, 2 generators
  - Diff & Match: 11 tools
  - Yara: 7 tools
- **IDB Management**: 6 tools
- **Collaborative RE**: 5 tools
- **Sync with Debugger**: 9 tools
- **Integration with Other Tools**:
  - General: 13 tools
  - Ghidra: 5 tools
  - BinNavi: 3 tools
  - Binary Ninja: 3 tools
  - Radare2: 2 tools
  - Frida: 4 tools
  - IntelPin: 2 tools
- **Specific Targets**:
  - General: 26 tools
  - GoLang: 2 tools
  - Windows Driver: 4 tools
  - PS3 & PS4: 4 tools
  - Loader & Processor: 33 tools
  - PDB: 4 tools
  - Flash & SWF: 2 tools
  - Malware Family: 4 tools
  - CTF: 1 tool
- **IDAPython**: 8 tools, 1 cheat sheet
- **Instruction Reference & Documentation**: 6 tools
- **Script Writing**:
  - General: 9 tools
  - Qt: 3 tools
  - Console & GUI: 3 tools
  - Templates: 2 tools
  - Other Languages: 2 tools
- **Legacy Tools**: 16 tools
- **Debug & Dynamic Data**:
  - General: 10 tools
  - DBI Data: 10 tools
  - Debugger Data: 4 tools
- **Decompiler & AST**: 14 tools
- **Deobfuscation**: 7 tools
- **Navigation & GUI**:
  - General: 15 tools
  - GUI Enhancement: 9 tools
  - Graph: 3 tools
  - Search: 3 tools
- **Android**: 7 tools
- **Apple/macOS/iOS/Objective-C/Swift/Mach-O**:
  - General: 5 tools
  - Kernel Cache: 3 tools
  - Mach-O: 3 tools
  - Swift: 3 tools
- **ELF**: 9 tools
- **Microcode**: 5 tools
- **Emulator**: 6 tools
- **Recent additions**: 4 tools
- **Part of Other Tools**: 4 tools
- **Vulnerability Research**:
  - General: 7 tools
  - ROP: 2 tools
- **Patching**: 7 tools
- **Other**: 3 tools
- **Function Management**:
  - General: 4 tools
  - Rename & Prefix & Tag: 6 tools
  - Navigation & Search: 5 tools
  - Demangle: 2 tools
- **Taint Analysis & Symbolic Execution**: 3 tools
- **String Analysis**: 8 tools
- **Encrypt & Decrypt**: 3 tools
- **Posts & Videos**:
  - Labeless Introduction: 6 posts
  - Reversing with IDA from Scratch: 24 posts
  - Using IDAPython to Make Your Life Easier: 6 original, 5 Chinese translations
  - Tool & Plugin & Script: 51 posts, 3 on loaders/processors, 1 on integration
  - Tips & Tricks: 10 posts
  - General posts: 125 posts
  - The IDA Pro Book translations: 5 posts
  - Reverse Engineering Code with IDA Pro: 2 posts
  - Reversing C Code with IDA: 5 posts
  - RE Practice: 11 general, 15 malware, 2 vulnerability analysis
  - Recent additions: 27 posts
  - IDA Itself: 4 posts
  - Microcode: 1 post
  - Against IDA: 1 post

#### Ghidra
- **Plugins & Scripts**:
  - Recent additions: 12 tools
  - Specific targets: 4 general, 18 loaders/processors, 2 Xbox
  - Integration: 2 Radare2, 5 IDA, 1 DBI, 1 Debugger
  - Skin & Theme: 1 tool
  - Ghidra-specific: 4 tools
  - Script writing: 1 other, 1 language
- **Posts & Videos**:
  - Recent additions: 30 posts
  - Vulnerability: 4 posts
  - Vulnerability analysis: 3 vuln hunting, 9 general, 9 malware
  - Script writing: 5 posts
  - Tips & Tricks section
  - Recent additions: 15 posts

#### x64dbg
- **Plugins & Scripts**: 63 recent additions, 1 x64dbg-specific
- **Posts & Videos**: 21 posts

#### OllyDbg
- **Plugins & Scripts**: 13 recent additions
- **Posts & Videos**: 122 posts

#### WinDBG
- **Plugins & Scripts**: 67 recent additions
- **Posts & Videos**: 155 posts

#### Radare2/Cutter
- **Plugins & Scripts**:
  - Recent additions: 76 tools
  - Radare2-specific: 1 tool
  - Integration: 4 general, 3 IDA
  - GUI: 4 general GUI, 5 Cutter-specific
- **Posts & Videos**: 167 uncategorized, 5 Cutter-specific

#### Cuckoo Sandbox
- **Tools**: 40 recent additions
- **Posts & Videos**: 62 posts

#### Binary Ninja
- **Plugins & Scripts**:
  - Recent additions: 58 tools
  - Integration: 2 general, 3 IDA
- **Posts & Videos**: 12 posts

#### Dynamic Binary Instrumentation (DBI)

**DynamoRIO**:
- **Tools**:
  - Recent additions: 8 tools
  - DynamoRIO-specific: 2 tools
  - Integration: 3 tools
- **Posts & Videos**: 15 posts

**IntelPin**:
- **Tools**: 18 recent additions
- **Posts & Videos**: Section available

**Frida**:
- **Tools**:
  - Recent additions: 100 tools
  - Integration: 1 general, 3 IDA, 2 Binary Ninja, 2 Radare2
  - Frida-specific: 1 tool
- **Posts & Videos**: 92 posts

**QBDI**:
- **Tools**: 1 tool
- **Posts**: 6 posts

**Other DBI**:
- **Tools**: 4 tools
- **Posts**: 1 post

### 3. Other Reverse Engineering Tools & Frameworks

#### angr
- **Tools**: 27 tools
- **Posts**: 4 posts

#### Debug Tools
- **Tools**: 116 tools
- **Posts**: Section available

#### BAP (Binary Analysis Platform)
- **Tools**: 26 tools
- **Posts**: Section available

#### BinNavi
- **Tools**: 3 tools
- **Posts**: 5 posts

#### Decompilers
- **Tools**: 73 tools
- **Posts**: Section available

#### Disassemblers
- **Tools**: 30 tools
- **Posts**: Section available

#### GDB (GNU Debugger)
- **Tools**: 80 tools
- **Posts**: 102 posts

#### Monitor Tools
- **Tools**: 29 tools

#### Other
- **Recent Tool Additions**: 284 tools
- **Other Tools**: 3 tools
- **Recent Post Additions**: Section available

## Related Projects

This repository is part of a larger collection by alphaSeclab:

1. **[sec-tool-list](https://github.com/alphaSeclab/sec-tool-list)**: All open source security tools collection (18K+ tools) in Markdown and JSON formats

2. **[awesome-network-stuff](https://github.com/alphaSeclab/awesome-network-stuff)**: Network security resources
   - Network communication: Proxy, SS, V2ray, GFW, Reverse Proxy, Tunnel, VPN, Tor, I2P
   - Network attack: MiTM, Port Knocking
   - Network analysis: Sniffing, Protocol Analysis, Network Visualization, Network Diagnostic

3. **[awesome-cyber-security](https://github.com/alphaSeclab/awesome-cyber-security)**: Offensive security resources
   - Vulnerability, Pentest, IoT Security, Data Exfiltration
   - Metasploit, BurpSuite, Kali Linux, C&C, OWASP
   - Anti-Virus, CobaltStrike, Recon, OSINT
   - Social Engineering, Password, Credential, Threat Hunting
   - Payload, WiFi Hacking, Post Exploitation, Privilege Escalation, UAC Bypass

4. **[awesome-rat](https://github.com/alphaSeclab/awesome-rat)**: Remote Access Trojan resources
   - Open source RAT tools for Windows, Linux, macOS, Android
   - Malicious RAT analysis reports

5. **[awesome-webshell](https://github.com/alphaSeclab/awesome-webshell)**: Webshell resources
   - 150+ GitHub projects
   - 200+ articles about webshells

6. **[awesome-forensics](https://github.com/alphaSeclab/awesome-forensics)**: Forensics resources
   - 300+ open source forensics tools
   - 600+ forensics-related articles

## Statistics Summary

### By Category
- **Windows Resources**: 500+ tools, 800+ posts
- **Linux Resources**: 150+ tools, 100+ posts
- **Apple/iOS/macOS Resources**: 150+ tools, 100+ posts
- **Android Resources**: 500+ tools
- **IDA Resources**: 400+ tools, 300+ posts
- **Ghidra Resources**: 50+ tools, 70+ posts
- **x64dbg Resources**: 60+ tools, 20+ posts
- **OllyDbg Resources**: 10+ tools, 120+ posts
- **WinDBG Resources**: 60+ tools, 150+ posts
- **Radare2 Resources**: 90+ tools, 170+ posts
- **Cuckoo Resources**: 40 tools, 60+ posts
- **Binary Ninja Resources**: 60+ tools, 10+ posts
- **DBI Tools**: 130+ tools, 110+ posts
- **Other Tools**: 500+ tools, 100+ posts

### Total
- **3,500+ Tools**
- **2,300+ Posts/Articles**

## How to Use This Repository

1. **For Beginners**: Start with the platform-specific sections (Windows, Linux, Android, iOS) to understand the fundamentals
2. **For Tool Users**: Navigate to your preferred tool section (IDA, Ghidra, etc.) for plugins and tutorials
3. **For Researchers**: Check the technique-specific sections (DBI, Decompilers, Symbolic Execution)
4. **For Reading**: Browse the posts and videos sections organized by topic and tool

## Language Versions

- **Chinese**: `Readme.md` (condensed), `Readme_full.md` (complete)
- **English**: `Readme_en.md` (condensed), `Readme_full_en.md` (complete)

## Contributing

This is a curated collection. For the most up-to-date and complete version, refer to `Readme_full.md` or `Readme_full_en.md`.

## License

Please refer to the main repository for license information.

---

**Last Updated**: 2025-11-16
**Repository**: [awesome-reverse-engineering](https://github.com/alphaSeclab/awesome-reverse-engineering)
