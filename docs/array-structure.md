# QuickBASIC 4.5 — 1-Dimensional Numeric Array Descriptor Structure

## Scope

This document describes the internal descriptor structure passed to external
assembly procedures when a one-dimensional numeric array is supplied as a
parameter in QuickBASIC 4.5 (BC.EXE + LINK.EXE, standalone EXE, medium model).

The structure described here has been experimentally validated for:

* INTEGER (%) arrays
* LONG (&) arrays
* Non-zero lower bounds
* BC.EXE standalone builds
* QLB IDE execution
* DOSBox and real hardware

This document does **not** claim completeness for:

* Multi-dimensional arrays
* Dynamic arrays (REDIM)
* String arrays
* User-defined types

Only fields explicitly marked as confirmed should be relied upon.

---

# 1. Parameter Passing Model

When a 1-D numeric array is passed to an external procedure:

```
DECLARE SUB Foo (a%())
CALL Foo(a%())
```

QuickBASIC pushes a single 16-bit value on the stack:

```
[bp+6] → offset (in DS) of array descriptor
```

This value is **not** a pointer to the element data.
It is a near pointer (offset in DS) to a descriptor structure.

---

# 2. Confirmed Descriptor Fields

Let:

```
desc = DS:[bp+6]
```

The following fields are experimentally confirmed:

| Offset | Size | Meaning              | Status    |
| ------ | ---- | -------------------- | --------- |
| +0     | WORD | Data offset          | Confirmed |
| +2     | WORD | Data segment         | Confirmed |
| +10    | WORD | Base offset          | Confirmed |
| +12    | WORD | Element size (bytes) | Confirmed |
| +14    | WORD | Element count        | Confirmed |
| +16    | WORD | Lower bound          | Confirmed |

---

## 2.1 Data Pointer

The physical start of array data is:

```
data_seg:data_off
```

Where:

```
data_off = [desc+0]
data_seg = [desc+2]
```

Element memory is contiguous.

Observed values:

* INTEGER (%) → element size = 2
* LONG (&) → element size = 4

This was validated by direct far dereference and comparison with known values.

---

## 2.2 Element Size

```
elementSize = [desc+12]
```

Confirmed by switching array types and observing descriptor changes.

---

## 2.3 Element Count

```
count = [desc+14]
```

Matches:

```
UBOUND(array) - LBOUND(array) + 1
```

Validated by resizing arrays and observing descriptor changes.

---

## 2.4 Lower Bound

```
lbound = [desc+16]
```

Validated by changing array lower bounds and observing descriptor updates.

---

# 3. Derived Relationship: Base Offset

The descriptor contains a secondary offset:

```
base_off = [desc+10]
```

Experimentally observed relationship:

```
base_off = data_off - (lbound * elementSize)
```

This enables QuickBASIC to compute logical element addresses as:

```
elementAddress = base_off + (index * elementSize)
```

This behavior has been validated for:

* INTEGER arrays
* LONG arrays
* Zero and non-zero lower bounds

---

# 4. Observed but Not Fully Decoded Fields

The following descriptor fields exist but are not yet fully decoded:

| Offset | Size | Observed Value       | Notes                             |
| ------ | ---- | -------------------- | --------------------------------- |
| +4     | WORD | 0                    | Unused in tested cases            |
| +6     | WORD | 0                    | Unused in tested cases            |
| +8     | WORD | 0x4001               | Likely flags / dimension encoding |
| +18    | WORD | 10 (in tested cases) | Meaning unclear                   |

Field +8 remained constant across:

* Type changes
* Bound changes

It likely encodes dimension count and/or allocation flags, but this has not
been conclusively decoded.

Field +18 does not equal element count in all cases and is not yet understood.

No assumptions should be made about these fields.

---

# 5. Practical Assembly Usage

For 1-D numeric arrays, only the following fields are required:

```
data_off    = [desc+0]
data_seg    = [desc+2]
elementSize = [desc+12]
count       = [desc+14]
```

Byte count for raw copy:

```
byteCount = count * elementSize
```

---

# 6. Example: Type-Generic MemCopy

This implementation copies any 1-D numeric array using only confirmed fields:

```
.MODEL medium
.CODE
PUBLIC MemCopy

MemCopy PROC FAR
    push bp
    mov  bp, sp

    push ds
    push es
    push si
    push di

    ; [bp+6] = from descriptor
    ; [bp+8] = to descriptor

    mov  si, [bp+6]
    mov  di, [bp+8]

    ; compute byteCount
    mov  cx, [si+14]      ; count
    jcxz done

    mov  ax, [si+12]      ; elementSize
    mul  cx               ; AX = elementSize * count
    mov  cx, ax

    ; source pointer
    mov  bx, si
    mov  si, [bx+0]
    mov  ax, [bx+2]
    mov  ds, ax

    ; destination pointer
    mov  bx, di
    mov  di, [bx+0]
    mov  ax, [bx+2]
    mov  es, ax

    rep movsb

done:
    pop  di
    pop  si
    pop  es
    pop  ds
    pop  bp
    retf 4
MemCopy ENDP
END
```

This implementation has been validated for:

* INTEGER arrays
* LONG arrays
* Non-zero lower bounds

---

# 7. Limitations

This document does not define:

* Multi-dimensional descriptor layout
* REDIM dynamic array behavior
* String array element descriptors
* Complete decoding of descriptor flags

Further instrumentation is required for those cases.

---

# 8. Summary

For 1-D numeric arrays in QuickBASIC 4.5:

* The stack receives a near pointer to a descriptor in DS.
* The descriptor contains a FAR pointer to contiguous element data.
* Element size, element count, and lower bound are explicitly stored.
* A base offset enables non-zero indexing.
* Only confirmed fields should be used in external assembly code.
