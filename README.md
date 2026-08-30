# Simulator for a Small Subset of Java Byte Code

**Language:** Python 3 (no external libraries required)
**Files:** `simulator.py`, `minmax.txt`, `sort.txt`, `matrixsum.txt`, `gen_sort.py`

## 1. Overview

`simulator.py` implements a stack-based virtual machine for the instruction
subset specified in the assignment:

```
ldc, iload, istore, iadd, isub, imul, idiv, ifeq, iflt, ifgt, read, print
```

The machine has two pieces of state:

- **Operand stack** — max size 10, used for computation.
- **Register set (local variables)** — 10 slots, indexed 0–9, used for storage.

A program is plain text, one instruction per line. Comments start with `#`.
A line ending in `:` is a **label** (a symbolic name for a jump target) and
does not occupy a program-counter slot.

## 2. Instruction semantics

| Instruction   | Effect                                                        |
|---------------|----------------------------------------------------------------|
| `ldc n`       | push constant `n`                                              |
| `iload i`     | push `regs[i]`                                                 |
| `istore i`    | pop top of stack, store into `regs[i]`                         |
| `iadd`        | pop b, pop a, push a+b                                         |
| `isub`        | pop b, pop a, push a-b                                         |
| `imul`        | pop b, pop a, push a*b                                         |
| `idiv`        | pop b, pop a, push a/b (truncated toward zero, as in Java)     |
| `ifeq t`      | pop a; if a == 0, jump to target `t`                           |
| `iflt t`      | pop a; if a < 0, jump to target `t`                             |
| `ifgt t`      | pop a; if a > 0, jump to target `t`                             |
| `read`        | read one integer from stdin, push it                           |
| `print`       | pop, print it                                                  |

`t` may be a label name (e.g. `L1`) or a raw numeric program address.

## 3. A design decision: emulating "goto"

The assignment's instruction subset intentionally has **no unconditional
jump**. But writing loops or "if/else" style skips without one is painful.
We emulate `goto target` with two instructions:

```
ldc 0
ifeq target
```

Since the constant `0` is always equal to `0`, `ifeq` here always branches —
giving an unconditional jump built entirely from instructions already in
the required subset. This idiom is used and commented everywhere it appears
in the test programs.

## 4. Running a program

```
python3 simulator.py minmax.txt
```

Input integers are read one per line from stdin as the program executes
`read` instructions.

## 5. The three required test programs

### (a) `minmax.txt` — min/max of three integers
Straight-line code (no loops needed): reads a, b, c; keeps running `min`
and `max` in two registers, using the goto-skip idiom to implement
`if (b < min) min = b;` style updates.

Java-like equivalent:
```java
int a = read(), b = read(), c = read();
int min = a, max = a;
if (b < min) min = b;
if (b > max) max = b;
if (c < min) min = c;
if (c > max) max = c;
print(min); print(max);
```

### (b) `sort.txt` — read n, then n integers, sort ascending, print

**Why this one needed a different approach.** The given instruction set has
no array instructions (no `iaload`/`iastore`) — exactly like real JVM
`iload`/`istore`, every register access must use a **compile-time-constant**
index. That means we cannot write an ordinary `for i in range(n): ...`
loop that indexes into an array with a *runtime* variable `i`, because the
register number in `iload`/`istore` can't itself be read from a register.

The standard workaround for register-only instruction sets with no
indirect addressing is to **statically unroll** the algorithm for a fixed
maximum size, and **guard** each unrolled block with a runtime bounds
check so it only executes when it's actually within the real (runtime) `n`.

Concretely, `sort.txt`:
- Reserves 5 registers (1–5) to hold up to `MAX_N = 5` elements, register 0
  holds `n`, register 9 is scratch space for swapping.
- Statically unrolls a full bubble-sort network (4 passes × 4 adjacent-pair
  comparisons), i.e. every comparison the algorithm could ever need for up
  to 5 elements is written out as literal code.
- Before every read and before every comparison/swap, it computes
  `(compile-time index) - n` and uses `iflt` to check whether that index is
  still inside the real, runtime-supplied `n`. If not, the block is skipped
  (again via the goto-skip idiom). This is what makes one fixed piece of
  code correct for any `n` from 1 up to 5.
- Only the first `n` (now sorted) registers are printed at the end, using
  the same guard.

Because hand-writing dozens of correctly-labelled guarded blocks is
extremely error-prone, `sort.txt` is **generated** by a small helper
script, `gen_sort.py`, included alongside it — this is standard practice
(a "compiler" emitting code for a fixed-size unrolled loop) and is exactly
the kind of thing you'd do by hand if writing 472 lines of assembly
yourself. `gen_sort.py` is heavily commented and can be re-run to change
`MAX_N` if a larger maximum is ever needed.

Java-like equivalent:
```java
int n = read();
int[] a = new int[n];
for (int i = 0; i < n; i++) a[i] = read();
for (int p = 0; p < n - 1; p++)
    for (int i = 0; i < n - 1; i++)
        if (a[i] > a[i+1]) { int t = a[i]; a[i] = a[i+1]; a[i+1] = t; }
for (int i = 0; i < n; i++) print(a[i]);
```
(The byte code implements the same algorithm, just unrolled/guarded
instead of using a real indexable array, since the ISA has none.)

### (c) `matrixsum.txt` — sum of two 2×2 matrices
Straight-line code, no branching: reads `a11,a12,a21,a22`, then
`b11,b12,b21,b22`, adds element-wise, prints the four sums in the same
order.

Java-like equivalent:
```java
int a11=read(), a12=read(), a21=read(), a22=read();
int b11=read(), b12=read(), b21=read(), b22=read();
print(a11+b11); print(a12+b12); print(a21+b21); print(a22+b22);
```

## 6. Testing performed

All three programs were run against multiple inputs (positive, negative,
zero, duplicate values, boundary sizes) and their output verified by hand.
See the accompanying test log for the exact runs performed, e.g.:

- `minmax.txt` with `(5, 9, 2)` → `2, 9`; with `(-3, -3, 7)` → `-3, 7`.
- `sort.txt` with `n=5` and values `(9,3,7,1,4)` → `1,3,4,7,9`; with `n=1`
  and value `(42)` → `42`; with duplicates and `n=5` → correctly ordered
  with repeats preserved.
- `matrixsum.txt` with two matrices including negative entries → correct
  element-wise sums.

## 7. Possible extensions (for reference, not implemented here)

Since real exam modifications will ask for new features, some natural
extensions this design supports cleanly: adding `goto` as a first-class
instruction (trivial — it's already emulated), adding array instructions
(`iaload`/`iastore`) to remove the need for unrolling in `sort.txt`,
adding more arithmetic/comparison ops (`irem`, `ineg`, `if_icmpeq`, etc.),
or adding a symbol table so labels can be forward- and backward-referenced
in one pass (already supported).
