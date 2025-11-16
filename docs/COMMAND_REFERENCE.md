# Command Reference - Awesome Reverse Engineering

Quick reference for common reverse engineering tools and commands found in this repository.

## Table of Contents
- [Repository Navigation](#repository-navigation)
- [IDA Pro](#ida-pro)
- [Ghidra](#ghidra)
- [x64dbg](#x64dbg)
- [Radare2](#radare2)
- [Frida](#frida)
- [GDB](#gdb)
- [Binary Analysis](#binary-analysis)
- [Android Tools](#android-tools)
- [iOS Tools](#ios-tools)
- [Windows Tools](#windows-tools)
- [Linux Tools](#linux-tools)

---

## Repository Navigation

### Quick Search Commands

```bash
# Clone the repository
git clone https://github.com/alphaSeclab/awesome-reverse-engineering.git
cd awesome-reverse-engineering

# Search for specific tool
grep -i "frida" Readme_en.md

# Find all Python tools
grep "\[Py\]" Readme_en.md

# Count tools in a section
grep -c "Star\]" Readme_en.md

# Extract all GitHub links
grep -oP 'https://github.com/[^)]+' Readme_en.md

# Find recently updated tools (within days)
grep "\[.*d\].*Star" Readme_en.md

# Find popular tools (1000+ stars)
grep "\*\*[0-9]\{4,\}\*\*Star" Readme_en.md
```

### Using the Documentation

```bash
# Open main index
cat INDEX.md | less

# View Claude's analysis
cat claude.md | less

# Search Claude's analysis for recommendations
grep -i "recommended" claude.md

# View usage guide
cat docs/USAGE_GUIDE.md | less

# Find learning paths
grep -A 20 "Learning Path" docs/USAGE_GUIDE.md
```

---

## IDA Pro

### Installation & Setup

```bash
# IDA Pro is commercial, download from:
# https://hex-rays.com/ida-pro/

# Install IDAPython plugins (example with FLARE-IDA)
git clone https://github.com/fireeye/flare-ida.git
cp -r flare-ida/python/* $IDA_DIR/python/
cp -r flare-ida/plugins/* $IDA_DIR/plugins/
```

### Common IDAPython Scripts

```python
# Basic IDA Python script template
import idaapi
import idautils
import idc

# Get current address
ea = idc.here()

# Get function name
func_name = idc.get_func_name(ea)

# List all functions
for func_ea in idautils.Functions():
    print(f"{hex(func_ea)}: {idc.get_func_name(func_ea)}")

# Find all strings
for string in idautils.Strings():
    print(f"{hex(string.ea)}: {str(string)}")

# Find all cross-references to a function
func_ea = idc.get_name_ea_simple("main")
for xref in idautils.XrefsTo(func_ea):
    print(f"Called from: {hex(xref.frm)}")

# Rename function
idc.set_name(ea, "my_function_name", idc.SN_NOWARN)

# Add comment
idc.set_cmt(ea, "This is my comment", 0)

# Get bytes at address
bytes_data = idc.get_bytes(ea, 16)

# Search for bytes
pattern = "48 8B 45 F8"  # mov rax, [rbp-8]
ea = idc.find_binary(0, idc.SEARCH_DOWN, pattern)
```

### Useful IDA Plugins (from repository)

```bash
# FLARE-IDA plugins
# 1. StackStrings - recover constructed strings
# Usage: Edit -> Plugins -> StackStrings

# 2. Struct Typer - apply structure types
# Usage: Right-click on variable -> Apply Callee Type

# 3. argtracker - track function arguments
# From IDAPython console:
python
from flare.argtracker import *
track_arg(func_ea, arg_num)


# BinCAT - static analysis
# Install: https://github.com/airbus-seclab/bincat
# Usage: Edit -> Plugins -> BinCAT

# HexRaysPyTools - class reconstruction
# Install: https://github.com/igogo-x86/HexRaysPyTools
# Usage: Right-click in decompiler -> HexRaysPyTools
```

### IDA Command Line

```bash
# Analyze file non-interactively
idat64 -A -S"myscript.py" binary.exe

# Batch processing
for file in *.exe; do
    idat64 -A -S"analyze.py" "$file"
done

# Export to text
idat64 -A -S"ida_export.py" binary.exe
```

---

## Ghidra

### Installation

```bash
# Download Ghidra from:
# https://ghidra-sre.org/

# Extract
unzip ghidra_10.x_PUBLIC_*.zip
cd ghidra_10.x_PUBLIC

# Run Ghidra
./ghidraRun

# Headless analysis
./analyzeHeadless <project_location> <project_name> \
    -import <file_to_import> \
    -postScript <script_name>
```

### Ghidra Scripting (Java)

```java
// Basic Ghidra script template
import ghidra.app.script.GhidraScript;
import ghidra.program.model.listing.*;
import ghidra.program.model.address.*;

public class MyScript extends GhidraScript {
    @Override
    public void run() throws Exception {
        // Get current program
        Program program = getCurrentProgram();

        // Get function manager
        FunctionManager funcMgr = program.getFunctionManager();

        // Iterate all functions
        for (Function func : funcMgr.getFunctions(true)) {
            println(func.getName() + " @ " + func.getEntryPoint());
        }

        // Find strings
        Listing listing = program.getListing();
        Data data = listing.getDefinedDataAt(currentAddress);

        // Search memory
        Address addr = find("Hello World");
        println("Found at: " + addr);
    }
}
```

### Ghidra Python (Jython)

```python
# Ghidra Python script
from ghidra.program.model.listing import *
from ghidra.program.model.symbol import *

# Get current program
program = getCurrentProgram()

# List all functions
fm = program.getFunctionManager()
for func in fm.getFunctions(True):
    print("{} @ {}".format(func.getName(), func.getEntryPoint()))

# Search for string
memory = currentProgram.getMemory()
found = findBytes(None, "Hello", 16)

# Decompile function
from ghidra.app.decompiler import DecompInterface
decompiler = DecompInterface()
decompiler.openProgram(currentProgram)
results = decompiler.decompileFunction(func, 30, monitor)
print(results.getDecompiledFunction().getC())
```

### Ghidra Headless Examples

```bash
# Analyze binary
analyzeHeadless /tmp/ghidra_projects MyProject \
    -import /path/to/binary \
    -postScript ListFunctions.py

# Batch analysis
analyzeHeadless /tmp/ghidra_projects BatchProject \
    -import /malware/samples \
    -recursive \
    -postScript AnalyzeAll.py

# Export to XML
analyzeHeadless /tmp/ghidra_projects ExportProject \
    -import binary.exe \
    -postScript ExportXml.py
```

---

## x64dbg

### Basic Commands

```
# Execution control
run / F9              - Run program
step / F7             - Step into
stepover / F8         - Step over
rtr                   - Run to return
bp <address>          - Set breakpoint
bc <address>          - Clear breakpoint

# Memory
d <address>           - Dump memory
dump <address>        - Open dump window
memmap                - Show memory map
strings               - Find strings

# Analysis
analysis              - Analyze current module
graph                 - Show control flow graph
xref <address>        - Find references

# Scripting
script <file.txt>     - Run script
```

### x64dbg Scripting Examples

```
// Find all calls to a function
ref GetProcAddress

// Set conditional breakpoint
bp kernel32.CreateFileW
SetBreakpointCondition 0, "wcscmp(arg.1, L\"secret.txt\") == 0"

// Dump memory region
savedata "dump.bin", 0x400000, 0x1000

// Trace execution
TraceSetLogFile "trace.log"
TraceStart 0x401000

// Search for pattern
find 0x400000, #55 8B EC#  // push ebp; mov ebp, esp
```

---

## Radare2

### Basic Usage

```bash
# Open binary
r2 binary.exe

# Analyze
aa                    # Analyze all
aaa                   # More aggressive analysis
aaaa                  # Even more analysis

# Navigation
s <address>           # Seek to address
s main                # Seek to main
sf                    # List functions
pdf                   # Print disassembly function
px 64 @ <addr>        # Print hex dump

# Information
ii                    # List imports
iE                    # List exports
iz                    # List strings
il                    # List libraries

# Cross-references
axt <address>         # References to
axf <address>         # References from

# Visual mode
V                     # Enter visual mode
VV                    # Visual graph mode
p                     # Cycle print modes
```

### Radare2 Scripting

```bash
# r2pipe Python
pip install r2pipe

# Python script
python
import r2pipe
r2 = r2pipe.open("binary.exe")
r2.cmd("aaa")  # Analyze
functions = r2.cmdj("aflj")  # Get functions as JSON
for func in functions:
    print(f"{func['name']} @ {hex(func['offset'])}")
r2.quit()


# r2 script file (script.r2)
#!/usr/bin/r2 -
aaa
s main
pdf
q

# Run script
r2 -i script.r2 binary.exe
```

### Common r2 Tasks

```bash
# Find strings
r2 -q -c "iz~password" binary.exe

# Disassemble function
r2 -q -c "s main; pdf" binary.exe

# Search for bytes
r2 -q -c "/x 4883ec20" binary.exe  # sub rsp, 0x20

# Extract strings to file
r2 -q -c "iz" binary.exe > strings.txt

# Graph function
r2 -q -c "s main; agf" binary.exe | dot -Tpng -o graph.png
```

---

## Frida

### Installation

```bash
# Install Frida
pip install frida-tools

# Install on Android device
adb root
adb push frida-server /data/local/tmp/
adb shell "chmod 755 /data/local/tmp/frida-server"
adb shell "/data/local/tmp/frida-server &"

# Install on iOS (jailbroken)
# Add Frida repository in Cydia/Sileo
```

### Basic Frida Usage

```bash
# List processes
frida-ps

# List USB device processes
frida-ps -U

# List installed apps (Android/iOS)
frida-ps -U -a

# Attach to process
frida -p 1234

# Spawn and attach
frida -f com.example.app

# Load script
frida -U -f com.example.app -l script.js

# REPL mode
frida -U -f com.example.app
```

### Frida JavaScript Examples

```javascript
// Hook function by address
Interceptor.attach(ptr("0x12345678"), {
    onEnter: function(args) {
        console.log("Called with:", args[0], args[1]);
    },
    onLeave: function(retval) {
        console.log("Returned:", retval);
    }
});

// Hook function by name (Android Java)
Java.perform(function() {
    var MainActivity = Java.use("com.example.MainActivity");
    MainActivity.checkLicense.implementation = function() {
        console.log("License check bypassed!");
        return true;
    };
});

// Hook native function (Android)
Interceptor.attach(Module.findExportByName(null, "open"), {
    onEnter: function(args) {
        var path = Memory.readUtf8String(args[0]);
        console.log("Opening:", path);
    }
});

// iOS Objective-C hooking
var NSString = ObjC.classes.NSString;
Interceptor.attach(ObjC.classes.ViewController['- validatePassword:'].implementation, {
    onEnter: function(args) {
        var password = ObjC.Object(args[2]);
        console.log("Password entered:", password.toString());
    }
});

// Memory scanning
Memory.scan(ptr("0x400000"), 0x1000, "48 8B ?? ?? ??", {
    onMatch: function(address, size) {
        console.log("Pattern found at:", address);
    },
    onComplete: function() {
        console.log("Scan complete");
    }
});

// Dump memory
var baseAddr = Module.findBaseAddress("libnative.so");
var data = Memory.readByteArray(baseAddr, 0x1000);
send({ type: 'dump', data: data });

// Replace function implementation
Interceptor.replace(targetFunc, new NativeCallback(function(arg1) {
    console.log("Hooked function called");
    return 0;
}, 'int', ['int']));
```

### Frida Python API

```python
import frida
import sys

# Attach to process
session = frida.attach("target_process")

# Or spawn
pid = frida.spawn(["com.example.app"])
session = frida.attach(pid)

# Load script
with open("hook.js", "r") as f:
    script = session.create_script(f.read())

# Message handler
def on_message(message, data):
    if message['type'] == 'send':
        print(message['payload'])
    elif message['type'] == 'error':
        print(message['stack'])

script.on('message', on_message)
script.load()
frida.resume(pid)
sys.stdin.read()
```

---

## GDB

### Basic Commands

```bash
# Start GDB
gdb ./binary
gdb -p <pid>          # Attach to process

# Execution
run                   # Run program
run arg1 arg2         # Run with arguments
continue / c          # Continue execution
next / n              # Step over
step / s              # Step into
finish                # Run until return

# Breakpoints
break main            # Break at function
break *0x12345678     # Break at address
break file.c:10       # Break at line
delete 1              # Delete breakpoint 1
disable 1             # Disable breakpoint 1
info breakpoints      # List breakpoints

# Examination
info registers        # Show registers
info functions        # List functions
info variables        # List variables
disassemble main      # Disassemble function
x/10i $rip            # Examine 10 instructions
x/10x $rsp            # Examine 10 hex values
x/s 0x12345678        # Examine string

# Memory
dump memory dump.bin 0x400000 0x401000
find 0x400000, +0x10000, "password"

# Backtrace
backtrace / bt        # Show call stack
frame 0               # Select stack frame
```

### GDB with Python (GEF/PEDA)

```bash
# Install GEF (GDB Enhanced Features)
bash -c "$(curl -fsSL https://gef.blah.cat/sh)"

# Install PEDA
git clone https://github.com/longld/peda.git ~/peda
echo "source ~/peda/peda.py" >> ~/.gdbinit

# GEF Commands
gef➤  checksec              # Check binary protections
gef➤  vmmap                 # Show memory map
gef➤  xinfo 0x12345678      # Info about address
gef➤  search-pattern "str"  # Search for pattern
gef➤  ropper                # Find ROP gadgets
gef➤  heap chunks           # Show heap chunks

# PEDA Commands
gdb-peda$ pattern create 200  # Create De Bruijn pattern
gdb-peda$ pattern offset 0x41414141  # Find offset
gdb-peda$ ropgadget           # Find ROP gadgets
gdb-peda$ shellcode           # Generate shellcode
```

### GDB Scripting

```python
# GDB Python script (script.py)
import gdb

class MyCommand(gdb.Command):
    def __init__(self):
        super(MyCommand, self).__init__("mycommand", gdb.COMMAND_USER)

    def invoke(self, arg, from_tty):
        # Get current frame
        frame = gdb.selected_frame()

        # Read register
        rip = gdb.parse_and_eval("$rip")
        print(f"RIP: {rip}")

        # Read memory
        inferior = gdb.selected_inferior()
        mem = inferior.read_memory(0x400000, 16)

        # Execute command
        output = gdb.execute("info registers", to_string=True)
        print(output)

MyCommand()

# Load in GDB:
# gdb> source script.py
# gdb> mycommand
```

---

## Binary Analysis

### file / strings / objdump

```bash
# Identify file type
file binary.exe
file -i binary.exe    # MIME type

# Extract strings
strings binary.exe
strings -e l binary.exe  # UTF-16LE
strings -n 10 binary.exe # Min length 10

# Disassemble
objdump -d binary.exe
objdump -M intel -d binary.exe  # Intel syntax
objdump -s -j .rodata binary.exe  # Dump section

# Headers
objdump -f binary.exe  # File headers
objdump -h binary.exe  # Section headers
objdump -t binary.exe  # Symbol table
```

### readelf (Linux)

```bash
# ELF header
readelf -h binary

# Section headers
readelf -S binary

# Program headers
readelf -l binary

# Symbol table
readelf -s binary

# Dynamic section
readelf -d binary

# Relocations
readelf -r binary

# Everything
readelf -a binary
```

### otool (macOS)

```bash
# Mach-O header
otool -h binary

# Load commands
otool -l binary

# Disassemble
otool -tV binary

# Objective-C info
otool -ov binary

# Shared libraries
otool -L binary
```

### PE Analysis (Windows)

```bash
# Using pefile (Python)
python
import pefile
pe = pefile.PE('binary.exe')
print(pe.dump_info())
for section in pe.sections:
    print(section.Name, hex(section.VirtualAddress))


# Using dumpbin (Visual Studio)
dumpbin /headers binary.exe
dumpbin /imports binary.exe
dumpbin /exports binary.exe
dumpbin /all binary.exe > analysis.txt
```

---

## Android Tools

### APK Analysis

```bash
# APK Tool - decompile APK
apktool d app.apk
cd app/
ls smali/  # View smali code

# Rebuild APK
apktool b app/ -o modified.apk

# Sign APK
keytool -genkey -v -keystore my-key.keystore -alias alias_name
jarsigner -verbose -keystore my-key.keystore modified.apk alias_name

# Install
adb install modified.apk
```

### dex2jar / jadx

```bash
# Convert DEX to JAR
d2j-dex2jar app.apk
# Output: app-dex2jar.jar

# Decompile with jadx
jadx -d output/ app.apk
cd output/
ls sources/  # Java source code

# GUI mode
jadx-gui app.apk
```

### ADB Commands

```bash
# Install/Uninstall
adb install app.apk
adb uninstall com.example.app

# List packages
adb shell pm list packages
adb shell pm list packages -3  # Third-party only

# Get APK path
adb shell pm path com.example.app

# Pull APK
adb pull /data/app/com.example.app-1/base.apk

# Logcat
adb logcat
adb logcat | grep "com.example"

# Shell
adb shell
su  # Root

# Forward port
adb forward tcp:8080 tcp:8080

# Start activity
adb shell am start -n com.example.app/.MainActivity

# Dump app info
adb shell dumpsys package com.example.app
```

---

## iOS Tools

### Frida on iOS

```bash
# List processes
frida-ps -U

# Trace crypto
frida-trace -U -i "CC*" -i "SecKey*" com.example.app

# Hook app
frida -U -f com.example.app -l hook.js
```

### class-dump

```bash
# Dump Objective-C headers
class-dump AppBinary -H -o headers/
cd headers/
ls *.h

# From IPA
unzip app.ipa
class-dump Payload/App.app/App -H -o headers/
```

### Hopper / IDA on iOS Binary

```bash
# Extract binary from IPA
unzip app.ipa
cd Payload/App.app/
file App  # Check if encrypted

# If encrypted, use tools from repository:
# - Clutch (iOS 10 and below)
# - frida-ios-dump
# - bfinject

# Decrypt with frida-ios-dump
git clone https://github.com/AloneMonkey/frida-ios-dump
cd frida-ios-dump
./dump.py com.example.app

# Analyze in IDA/Hopper
ida64 decrypted.ipa
```

---

## Windows Tools

### Process Monitor (Procmon)

```
# From repository: Windows -> Tools -> Procmon section (3 tools)
# Download: https://docs.microsoft.com/sysinternals/procmon

# Useful filters:
Process Name -> is -> target.exe
Operation -> contains -> Write
Path -> contains -> secret

# Export to CSV for analysis
# Save as Procmon.csv
```

### PE Inspection

```powershell
# Using CFF Explorer (GUI)
# Download from repository: Windows -> PE section

# Using PowerShell
Get-AuthenticodeSignature binary.exe
Get-FileHash binary.exe -Algorithm SHA256

# Check imports
dumpbin /imports binary.exe

# Check exports
dumpbin /exports binary.dll
```

### DLL Injection

```cpp
// From repository: Windows -> DLL -> DLL Injection (67 tools)
// Example using CreateRemoteThread

HANDLE hProcess = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
LPVOID pRemoteAddr = VirtualAllocEx(hProcess, NULL, strlen(dllPath),
                                     MEM_COMMIT, PAGE_READWRITE);
WriteProcessMemory(hProcess, pRemoteAddr, dllPath, strlen(dllPath), NULL);
HANDLE hThread = CreateRemoteThread(hProcess, NULL, 0,
    (LPTHREAD_START_ROUTINE)GetProcAddress(GetModuleHandle("kernel32.dll"), "LoadLibraryA"),
    pRemoteAddr, 0, NULL);
```

---

## Linux Tools

### strace / ltrace

```bash
# System call trace
strace ./binary
strace -e open,read,write ./binary  # Specific calls
strace -p 1234                       # Attach to PID
strace -o trace.log ./binary         # Output to file

# Library call trace
ltrace ./binary
ltrace -c ./binary  # Count calls
ltrace -e malloc+free ./binary  # Specific calls
```

### ldd / nm

```bash
# List dependencies
ldd ./binary
ldd -v ./binary  # Verbose

# Symbol table
nm ./binary
nm -D ./binary   # Dynamic symbols only
nm -u ./binary   # Undefined symbols
nm -C ./binary   # Demangle C++ names
```

### ELF Manipulation

```bash
# Using patchelf
patchelf --set-rpath /custom/path ./binary
patchelf --set-interpreter /lib64/ld-linux-x86-64.so.2 ./binary
patchelf --print-rpath ./binary

# Using objcopy
objcopy --only-section=.text binary text.bin
objcopy --add-section .custom=data.bin binary new_binary
```

---

## Quick Tips

### Common Patterns

```bash
# Find main function
# IDA: Jump to address 0x401000 (typical)
# Ghidra: Search for "main" in symbol tree
# Radare2: s main; pdf
# GDB: break main

# Bypass license check (generic approach)
# 1. Find string "Invalid license"
# 2. Find xref to string
# 3. Patch conditional jump (je -> jmp)
# 4. Or hook function to return true

# Dump decrypted strings
# IDA: Use FLARE StackStrings plugin
# Frida: Hook decryption function, log output
# x64dbg: Set breakpoint after decryption, dump memory

# Find crypto
# Search for constants: 0x67452301 (MD5), 0x6A09E667 (SHA256)
# Search for imports: CryptEncrypt, CC_SHA256, etc.
```

### Scripting Automation

```bash
# Batch processing with Python
for file in samples/*.exe; do
    python analyze.py "$file" > "results/$(basename $file).txt"
done

# Parallel processing
find samples/ -name "*.exe" | parallel python analyze.py {} > {}.txt
```

---

**Last Updated**: 2025-11-16
**Version**: 1.0
**Note**: Commands and examples are based on tools documented in the awesome-reverse-engineering repository
