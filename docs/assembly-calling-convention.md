––––––––––––––––––––––––––––––––––––––––––––
QuickBASIC 4.5 ↔ Assembly Calling Convention
BC.EXE + LINK.EXE (Standalone EXE)
––––––––––––––––––––––––––––––––––––––––––––

This document describes the exact calling convention used when
QuickBASIC 4.5 calls 16-bit x86 assembly routines in a standalone
executable built with BC.EXE and LINK.EXE.

This applies to:

DOSBox

MiSTer ao486

Real 386/486 hardware

This does NOT apply to:

QLB / IDE calling conventions

CALL ABSOLUTE

Register-based parameter passing examples

Core Rules

All external QuickBASIC procedures are called FAR.

Arguments are passed on the stack.

Arguments are pushed left-to-right.

The callee cleans the stack.

INTEGER (%) return values are returned in AX.

BYVAL vs BYREF changes what is passed, not where.

FAR calls change stack offsets compared to NEAR calls.

BASIC Declarations

BYVAL (pass values):

DECLARE FUNCTION AddByVal% (BYVAL a%, BYVAL b%)

BYREF (default, pass addresses):

DECLARE FUNCTION AddByRef% (a%, b%)

Notes:

% is a signed 16-bit INTEGER.

Without BYVAL, QuickBASIC passes addresses.

BASIC declarations must match the ASM implementation.

What QuickBASIC Does at Call Time

For a call like:

r% = AddByVal%(a%, b%)

QuickBASIC conceptually does:

Push a%

Push b%

FAR CALL to the procedure

Expects return value in AX

Expects callee to clean the stack

For BYREF:

Push address of a% (offset in DS)

Push address of b%

FAR CALL

Same return expectations

FAR Stack Layout (CRITICAL)

Inside the assembly routine, after:

push bp
mov bp, sp

The stack layout is:

[bp+0] saved BP
[bp+2] return IP
[bp+4] return CS
[bp+6] second argument (b% or &b%)
[bp+8] first argument (a% or &a%)

Key points:

FAR CALL pushes IP then CS.

QuickBASIC pushes arguments before the call.

Left-to-right pushing means the last argument is closest
to the return address.

This layout is different from NEAR calls and from C.

BYVAL: INTEGER Values

BASIC:

DECLARE FUNCTION AddByVal% (BYVAL a%, BYVAL b%)

ASM logic:

Read a% from [bp+8]

Read b% from [bp+6]

Return result in AX

Use RETF 4 to pop two arguments

Example logic:

push bp
mov bp, sp
mov ax, [bp+8]
add ax, [bp+6]
pop bp
retf 4

BYREF: INTEGER Addresses

BASIC:

DECLARE FUNCTION AddByRef% (a%, b%)

ASM logic:

Stack contains offsets, not values.

Offsets are relative to DS.

Dereference each pointer to read the value.

Example logic:

push bp
mov bp, sp
mov bx, [bp+8] ; &a%
mov ax, [bx] ; a%
mov bx, [bp+6] ; &b%
add ax, [bx]
pop bp
retf 4

Addressing Summary

BYVAL:

Stack contains values

Read directly from [bp+8], [bp+6]

BYREF:

Stack contains offsets

Load offset, then dereference via DS

Register Preservation Rules

You MAY clobber:

AX (return value)

BX

CX

DX

FLAGS

You MUST preserve:

BP (if used)

DS

ES

SS

SP

SI

DI

Do not modify DS or ES unless you save and restore them.

Return Semantics

INTEGER return value is placed in AX.

No return pointer is used.

No memory write-back occurs.

Caller reads AX directly.

One-Page Rule Summary

External QB calls are FAR.

Arguments are pushed left-to-right.

[bp+8] = first argument.

[bp+6] = second argument.

BYVAL passes values.

Default passes pointers (DS).

Return INTEGER in AX.

Use RETF 4 for two INTEGER arguments.

Do NOT reuse IDE/QLB register conventions.
