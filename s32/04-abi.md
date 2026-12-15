# 04. The ABI of S-32

Status: level 1–2 (contract).
Scope: the calling convention, the passing of arguments and results,
strings, slices, structures, arrays, the call frame, naked functions,
register variables.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 4.1. General

- The calling convention of S-32 is the family's reference one (Part IV
  of the source): native backends follow it **by principles**, not by the
  literal names of registers — arguments in the target architecture's
  first registers, the result in the first, callee-saved set apart,
  temporaries set apart, strings as two slots, caller-cleanup.
- The registers' roles — 01; the transfer unit on the stack is the word,
  4 bytes; the alignment of stack arguments is 4 (03, 3.2; 02, 2.5).
- The mechanics of CALL/RET and PUSH/POP — 02, 2.6; the stack's layout —
  03, 3.4.

## 4.2. Arguments and the result

- **Arguments — R1–R4**: four registers. A slot is a word; an argument
  occupies as many slots as its size demands (4.5).
- **The total capacity is 4 slots.** Should the total number of argument
  slots exceed 4 — the rest goes through the stack (4.3).
- **The result — R1.** R1's role is doubled: until the result is written,
  R1 is a legitimate argument No. 1; the callee writes the result after
  reading the arguments (01, 1.3) — fixed here.
- **Returning a pair** — as a string (4.5): R1 — the first element, R2 —
  the second [TBD — R2 is the second argument; until the result is
  written this is legitimate, no conflict, mirroring R1].

## 4.3. Passing through the stack and caller-cleanup

- **The order of stack arguments — from N down to 5**: the caller pushes
  the last argument first, the first of the stack ones last. The effect:
  argument No. 5 lies below all the other stack arguments — nearest to
  the return address (consistent with the frame's layout, 4.6).
- **Caller-cleanup.** The caller cleans the stack arguments: after RET
  the caller adds to SP the size of what it cleans. The rationale — a
  fact of the spec (Part IV); the bonus — future variadic forms: with
  caller-cleanup the callee need not know the argument count.
- The units agree: PUSH/POP move SP by a word; arguments are pushed as
  words; multi-word values — by slots [TBD — the field order of
  multi-slot values on the stack — resolved by analogy with the frame,
  4.6].

## 4.4. Strings, slices, structures, arrays

- **A string is a fat pointer, two slots: (ptr, len), ptr first.** When
  passed — two registers or two stack slots. When returned — R1 (ptr)
  and R2 (len).
- **A slice T[]** — the same: ptr, len, ptr first. Two slots.
- **An array T[N]** — a pointer to the first element; the length comes
  from the type. One slot.
- **A structure — by value; each field takes its own slot.** Up to 4
  fields — in R1…R4 (one field per register).
- **A structure of 5+ fields — through a pointer:** the caller passes the
  pointer **as the first argument — slot 0**; the callee stores the
  structure at the pointer and returns the same pointer in R1. The
  consequence: the logical arguments then occupy R2… (shifted by one
  slot) [TBD — a consequence of the spec's "slot 0"; the alternative —
  the hidden pointer in the last slot, rejected: the source names slot 0
  precisely].
- The fields' layout in memory is not ABI but the compiler: by default it
  is not guaranteed (Part IV, 4.10); #[repr(NAME)] belongs to the
  language, not the architecture. The ABI passes a structure by slots in
  the fields' order as the compiler wrote it [TBD — the field order is
  visible to the compiler only; the contract is the slots, not the
  offsets].

## 4.5. Slots: a digest

| Type | Slots | How |
|---|---|---|
| int | 1 | a register or a stack slot |
| byte | 1 | a word holding the byte's value (sign-extended on read, 02, 2.5) |
| str<byte> | 2 | ptr, len |
| a slice T[] | 2 | ptr, len |
| an array T[N] | 1 | a pointer |
| a structure of ≤ 4 fields | N ≤ 4 | one field per slot |
| a structure of 5+ fields | 1 | a pointer (slot 0) |

## 4.6. The call frame

The mechanics: CALL pushed the return address (02, 2.6); the callee's
prologue:

```
PUSH R30            ; save the caller's FP
MOV  R30, R31       ; FP = SP — the frame starts here
; then PUSH R5..R15, if the function uses them
```

The layout after the prologue:

| Offset from FP | Contents |
|---|---|
| FP + 0 | the former FP |
| FP + 4 | the return address |
| FP + 8, +12, … | the stack arguments: No. 5, No. 6, … (upward) |
| FP − 4, −8, … | local data (downward, toward the stack's sole) |

- The local data grows downward from FP — toward the heap approaching
  the stack; the locals' depth is bounded by the collision with the heap
  (03, 3.4).
- The epilogue: restore the saved R5–R15, POP R30, RET.
- **FP is the exception from caller-cleanup.** The prologue and epilogue
  are the callee's duty; FP is restored by it from [FP+0].
- Naked functions (4.8) need not follow this layout — there is no
  prologue or epilogue; the programmer answers for everything.

## 4.7. Register preservation across a call

- **R5–R15 — callee-saved**: a function using them saves on entry and
  restores on exit (01, 1.5).
- **R17–R29 — caller-saved**: not obliged to survive a call; the caller
  saves what it needs afterward.
- **R1–R4, R30, R31** — their own roles: R1–R4 — arguments and result,
  R30 — FP (restored by the callee), R31 — SP (saved implicitly by the
  CALL/RET mechanics).
- **COND (R16) — caller-saved.** Rationale: COND is the state between CMP
  and a branch; a call caught between them would rewrite it (the callee
  is free to CMP). The alternative — callee-saved: then every function
  must save COND on entry and restore it on exit — a tax on all functions
  for a rare case. The compiler's discipline: do not place a call between
  CMP and the branch; if needed — re-load the comparison after the call
  [TBD — a purely architectural decision; the source is silent about COND
  across calls].

## 4.8. Entry points, naked functions, register variables

- **The entry point is main**; it may be overridden by #[entry]; there is
  one entry point (Part IV, 4.6).
- **Naked functions** (Part IV, 4.7): without a prologue or epilogue; the
  backend generates no FP saving, no frame, no FP restoring; the
  programmer answers for saving/restoring the registers.
- **Register variables** (Part IV, 4.8): a variable may be bound to a
  register; with C interop the register is freed or saved as needed; the
  programmer must know which register is occupied.
- **Inlining** (Part IV, 4.9): always, never, or by size; by default —
  the backend's discretion.

## 4.9. What is not here

- The memory layout and the initial values — 03-memory.md.
- Syscalls — 05-syscalls.md.
- The fields' memory layout (repr) — the compiler and the language (4.4).
- The flags Z/C as ABI state — there are none (00, 0.5).

## 4.10. Decision registry (brief)

| Decision | Why |
|---|---|
| The register arguments' capacity — 4 slots | A fact of the spec, R1–R4 (4.2) |
| Stack arguments from N down to 5 | No. 5 nearest to the return address — consistent with the frame (4.3, 4.6) |
| Caller-cleanup | A fact of the spec; prepares variadic forms (4.3) |
| The result — R1, after the arguments are read | R1's doubled role resolved by order (4.2, 01, 1.3) |
| A string/slice — ptr, len, ptr first | A fact of the spec, "two slots" (4.4) |
| A structure of 5+ — a hidden pointer in slot 0 | A fact of the spec; the logical arguments shift into R2… (4.4) [TBD] |
| COND — caller-saved | The callee-saved tax on all functions for a rare case; the discipline is the compiler's (4.7) [TBD] |
| The frame: FP+0 the former FP, FP+4 the return address, locals downward | The standard layout; consistent with the pre-decrement PUSH (4.6) |
