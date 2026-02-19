# QuickBASIC 4.5 Array Descriptor Layout

This document summarizes the experimentally derived structure of the QuickBASIC 4.5 array descriptor for:

* Static numeric arrays
* Dynamic numeric arrays
* TYPE arrays
* String arrays
* Multi-dimensional arrays

All conclusions are based on direct memory inspection and behavioral validation.

---

# Descriptor Length

For an array with `n` dimensions:

Descriptor size (in words):

```
7 + (2 × n)
```

Words beyond this range are not part of the descriptor.

---

# Common Fields (All Array Types)

These fields appear in every descriptor format.

| Word | Meaning                 |
| ---- | ----------------------- |
| 5    | Flags + dimension count |
| 6    | Adjusted base offset    |
| 7    | Element size (bytes)    |
| 8+   | Dimension descriptors   |

## Flags (Word 5)

Low byte = number of dimensions

High bits:

| Bit   | Meaning                    |
| ----- | -------------------------- |
| 4000h | Static numeric/TYPE array  |
| 8000h | String array               |
| 0100h | Dynamic numeric/TYPE array |

Combinations observed:

| Array Type         | Word5 |
| ------------------ | ----- |
| Static numeric 1D  | 4001h |
| Static numeric 2D  | 4002h |
| Static string 1D   | 8001h |
| Dynamic numeric 1D | 0101h |
| Dynamic numeric 2D | 0102h |

Dynamic string arrays in QB45 use the static string descriptor format (see below).

---

# Dimension Storage

Dimensions are stored in reverse order (last dimension first).

Per dimension:

```
[element_count]
[lower_bound]
```

Example: `DIM a(3,3,3)`

Stored as:

```
Dim3 count
Dim3 lower
Dim2 count
Dim2 lower
Dim1 count
Dim1 lower
```

Element count = (upper − lower + 1)

---

# Adjusted Base Offset (Word 6)

The adjusted base allows direct indexing without subtracting the lower bound.

```
adjusted_base = data_offset − (lower_bound × element_size)
```

Address computation (row-major order):

For dimensions (i1, i2, ..., in):

```
offset = base
       + (i1 × stride1)
       + (i2 × stride2)
       + ...
```

Last dimension varies fastest.

Stride calculation (not stored in descriptor):

```
S_last = element_size
S_prev = (count_last × element_size)
S_prev2 = (count_prev × count_last × element_size)
```

---

# Static Numeric / TYPE Arrays

Descriptor layout:

| Word | Meaning       |      |
| ---- | ------------- | ---- |
| 1    | Data offset   |      |
| 2    | Data segment  |      |
| 3    | 0             |      |
| 4    | 0             |      |
| 5    | 4000h         | dims |
| 6    | Adjusted base |      |
| 7    | Element size  |      |
| 8+   | Dimensions    |      |

Data pointer is direct and immediate.

---

# Dynamic Numeric / TYPE Arrays

Created via `$DYNAMIC` + `REDIM`.

Descriptor layout:

| Word | Meaning                       |      |
| ---- | ----------------------------- | ---- |
| 1    | 0                             |      |
| 2    | Heap segment                  |      |
| 3    | Heap block offset             |      |
| 4    | Allocation generation counter |      |
| 5    | 0100h                         | dims |
| 6    | Adjusted base                 |      |
| 7    | Element size                  |      |
| 8+   | Dimensions                    |      |

Data pointer is indirect via heap metadata.

Words 2–4 change across REDIM operations.

---

# Static String Arrays

String arrays are arrays of 4-byte string descriptors.

Descriptor layout:

| Word | Meaning                          |      |
| ---- | -------------------------------- | ---- |
| 1    | Data offset                      |      |
| 2    | Data segment                     |      |
| 3    | 0                                |      |
| 4    | Total byte size of array storage |      |
| 5    | 8000h                            | dims |
| 6    | Adjusted base                    |      |
| 7    | 4 (string descriptor size)       |      |
| 8+   | Dimensions                       |      |

Total byte size = element_count_total × 4

REDIM rebuilds this static format in-place.

Dynamic string arrays in QB45 do not use the dynamic numeric heap descriptor format.

---

# COMMON Arrays

`COMMON` affects storage placement but does not alter descriptor structure.

Descriptor format remains identical to its static or dynamic variant.

---

# Confirmed Behaviors

✔ Row-major memory layout
✔ Last dimension varies fastest
✔ Negative lower bounds correctly adjust base
✔ Descriptor size rule holds for 1D, 2D, 3D
✔ REDIM updates dynamic numeric heap metadata
✔ String arrays always use 4-byte elements

---

# Areas for Further Testing

The following areas may provide additional refinement:

1. REDIM PRESERVE on dynamic numeric arrays
2. COMMON + $DYNAMIC combinations
3. Large model behavior (segment changes)
4. Arrays of user-defined TYPE containing strings
5. Interaction with far heap exhaustion

At present, the descriptor system for QuickBASIC 4.5 arrays is structurally characterized across all major array classes.
