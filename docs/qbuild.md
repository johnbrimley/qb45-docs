# QBUILD – QuickBASIC Build Orchestrator

## Purpose

`qbuild.exe` is a QuickBASIC-based build tool that orchestrates:

* TASM assembly compilation
* QuickBASIC compilation (BC.EXE)
* Linking (LINK.EXE)
* QLB generation for IDE use
* Log capture
* Batch file generation

It assumes a DOS environment and standalone BC/LINK workflow.

---

# 1. Environment Requirements

On startup, QBUILD validates the following:

## Required Directories

* `C:\QBUILD`

If missing → FAIL.

## Required Files

* `C:\QBUILD\QBUILD.INI`

If missing → FAIL.

---

# 2. qbuild.ini Format

```
TASM_PATH=C:\TASM\BIN
QB45_PATH=C:\QB45
```

## Required Validations

From INI values:

* `%TASM_PATH%\TASM.EXE`
* `%QB45_PATH%\BC.EXE`
* `%QB45_PATH%\LINK.EXE`
* `%QB45_PATH%\BQLB45.LIB`
* `%QB45_PATH%\BCOM45.LIB`

If any missing → FAIL.

---

# 3. Project File Detection

QBUILD scans current directory for:

```
*.bld
```

If none found → FAIL.

If more than one found → FAIL.

Exactly one required.

---

# 4. .bld File Format

Example:

```
[name]
myProgram

[qb]
program.bas
mylib.bas

[asm]
fastMath.asm
```

## Sections

### [name]

Single line.
Output executable name.

### [qb]

List of .BAS files.
Order matters.

### [asm]

List of .ASM files.
Order matters.

---

# 5. Directory Structure (Created If Missing)

```
build\
    obj\
        asm\
        qb\
    lib\
        asm\
    bin\
```

Also:

```
build\build.log
```

---

# 6. Build Pipeline

---

## Step 1 – Assemble

For each file in `[asm]`:

Command:

```
%TASM_PATH%\TASM.EXE /l file.asm, build\obj\asm\file.obj, build\obj\asm\file.lst
```

Failure conditions:

* Missing source file
* Non-zero exit code

All stdout/stderr appended to:

```
build\build.log
```

---

## Step 2 – Create QLB For Each ASM

For each ASM object file:

```
%QB45_PATH%\LINK.EXE build\obj\asm\file.obj, build\lib\asm\file.qlb, build\lib\asm\file.map, BQLB45.LIB
```

Failure → abort.

---

## Step 3 – Compile BASIC Files

For each file in `[qb]`:

```
%QB45_PATH%\BC.EXE /o file.bas build\obj\qb\file.obj build\obj\qb\file.lst
```

Failure → abort.

---

## Step 4 – Final Link

All QB objects + all ASM objects linked into final EXE.

Command format:

```
%QB45_PATH%\LINK.EXE \
    build\obj\qb\file1.obj + \
    build\obj\qb\file2.obj + \
    build\obj\asm\file1.obj + \
    build\obj\asm\file2.obj, \
    build\bin\myProgram.exe, \
    build\bin\myProgram.map, \
    BCOM45.LIB
```

Failure → abort.

---

# 7. Logging Strategy

Each SHELL call uses:

```
COMMAND /C <command> >> build\build.log
```

Additionally:

* Console prints step progress
* build.log contains complete tool output

Optional enhancement:

Capture ERRORLEVEL and print summary.

---

# 8. Generated Batch Files

## run.bat

```
@echo off
build\bin\myProgram.exe
```

## launch.bat

```
@echo off
%QB45_PATH%\QB.EXE program.bas mylib.bas /L build\lib\asm\fastMath.qlb
```

If multiple ASM files exist, include multiple `/L` entries.

---

# 9. Failure Model

At any failure:

* Print error message
* Print which step failed
* Exit immediately
* Do NOT continue

---

# 10. Implementation Notes (QB Constraints)

* Use `SHELL` for tool invocation
* Use `DIR$` to locate `.bld`
* Use LINE INPUT for parsing
* Use simple INI parser (split on `=`)
* No dynamic memory tricks required

---

# 11. Future Extensions

* Incremental build detection (timestamp compare)
* Multiple build configurations
* Debug vs Release flags
* Clean target
* Dependency tracking
* Automatic VESA stub injection

---

# End Specification

This document defines expected behavior before implementation begins.
