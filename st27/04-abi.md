# 04. The ABI of S-T-27

Status: level 1–2 (contract).
Scope: the calling convention — register roles at a call, argument
passing, results, the frame, prologue/epilogue, strings, structures.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 4.1. General

- Register roles — 01-registers.md; here — how the roles work at a call.
- Both stacks grow downward, writes are pre-decrement (03, 3.4): DEC R24,
  then write through R24.
- The kinds of call: CALL addr / CALL Rn / RET (02, 2.8). CALL pushes the
  return address onto the system stack.
- There is no direct access to the PSR from general instructions (01,
  1.8 [TBD]) — a comparison inside a callee does not survive the call;
  compare again after the return.

## 4.2. Register classes and preservation

| Registers | Who saves | Meaning |
|---|---|---|
| R0 | — | hardware zero, not preserved |
| R1–R6 | the caller | arguments and the result |
| R7–R14 | the callee | callee-saved |
| R15–R22 | the caller | temporaries |
| R23 | the callee | the arithmetic stack — rule 4.3 |
| R24 | the CALL/RET mechanism | the system stack |
| R25 | the callee | FP |
| R26 | the callee | GP |

The tally: of 27 registers, 16 are callee-saved (R7–R14, R23, R25, R26) —
but only those a function actually touches need saving. R24 is not
"preserved" — it is managed by CALL/RET and the prologue/epilogue.

## 4.3. The arithmetic stack across a call

**R23 on a function's exit must equal R23 on its entry** [TBD — fixed
here, or amended].

Rationale: the arithmetic stack is one contiguous region growing downward
from its start (18,954; 03, 3.5). If every function saves R23 in the
prologue and restores it in the epilogue, its PUSH/POP nest *below* the
caller's data — the frames of the arithmetic stack nest like the frames
of the system one. The heap grows upward toward them — the same single
write check (03, 3.4) covers the whole nesting depth.

The price: a function using PUSH/POP must save R23 and restore it; one
that does not — spends no instruction.

## 4.4. Arguments

- The first six arguments — R1…R6 (01, 1.4).
- The seventh and beyond — on the system stack, pushed right to left:
  the caller, before CALL, stores the arguments starting with the last
  (DEC R24; STORE…), so that on entry R24+1 is the last stack argument,
  R24+2 the one before it.
- Cleanup of the stack arguments is done by the **caller** after the
  return (INC R24 × n) [TBD — the alternative: cleanup by the callee].
  The choice: the caller — a future variadic form [DEFERRED] stays
  simpler, and the callee knows its entrance exactly.
- The shift under a hidden argument (4.8): the hidden pointer occupies
  R1, the user arguments shift one register: R2…R6, then the stack.

## 4.5. Results

- The ordinary result — R1.
- A multi-word result — by the rules of structures (4.8): ≤ 4 words —
  R1…R4; more — the hidden pointer (sret): the caller allocates the
  space, passes the pointer as the first (hidden) argument, the callee
  writes into it and returns the same pointer in R1 [TBD].
- The result sits in R1 after RET; reading it is the caller's work.

## 4.6. The frame and the prologue/epilogue

The frame layout after the prologue [TBD — to be aligned with the VM]:

| Position | Contents |
|---|---|
| R24 | the top: saved callee-saved registers, downward as saved |
| R25 (= R24 after the prologue) | the caller's saved FP |
| R25+1 | the return address |
| R25+2 and up | the stack arguments: R25+1 — the last, R25+2 — the one before |
| R25−k | the locals, k = 1, 2, … |

The prologue order (a function with saves):

```
DEC R24            ; room for the save
STORE R25, R0, R24 ; the old FP
MOV  R25, R24      ; FP = the current top
DEC R24            ; then R7–R14 saved as needed
STORE R7,  R0, R24
...
DEC R24            ; allocating the locals
STORE R23, R0, R24 ; saving R23, if the function uses the arithmetic stack
```

The epilogue order is the reverse: restore R23, leave the locals
(R24 is going away anyway), restore R7–R14, restore R25, RET.

Every intermediate step is DEC/STORE or LOAD/INC: the base set's save
instructions address only the arithmetic stack (02, 2.7), so the prologue
is assembled from general instructions. Access to a local: `LOAD Rd, R25,
Rt`, where Rt is the offset loaded by LOADI (−13…+13) or by Horner's
chain. LOAD has no immediate-offset field — the price of the format of
02; an in-instruction offset is a candidate for the prefixed instructions
[DEFERRED].

## 4.7. Strings

A string is **two cell-slots**: (pointer, length) [TBD — fixed here, or
amended].

- The pointer — to the first character; a character is a whole word (03,
  3.2), the addressing unit.
- The length — in characters (cells).
- Passing as an argument — two adjacent registers: the pointer in the
  lower of the pair, the length in the next [TBD — the order of slots].
- String literals live in the literals region (03, 3.3); mutable strings
  — in the string heap, allocated through heap_top_addr (03; the
  allocation semantics — 06).
- The length is stored next to the pointer, not in memory by the string:
  a string is a value of the language, not an object in memory with a
  header. There is no null terminator; the length is part of the value.

## 4.8. Structures

- A structure of ≤ 4 words — by value in adjacent registers, starting
  with R1; the fill goes by field order, junior fields in junior numbers
  [TBD — the field order].
- A structure of 5+ fields (or wider than 4 words) — by the hidden
  pointer: the caller allocates a copy (the system stack or statics),
  passes the pointer as the first argument (R1), the user arguments shift
  by one.
- Returning a structure — mirrored: ≤ 4 words — R1…R4; more — sret (4.5).
- Nested structures and arrays — laid out by the same rules, recursively
  [TBD — there is no alignment: a cell is a word, everything is aligned
  by definition (03, 3.2)].

## 4.9. tekum and extended values

- tekum is passed as words: tekum values are trit sequences (07, 7.4);
  the widths relative to the language types [DEFERRED — 07, 7.4]. When
  07 resolves, this section is to be amended: how many words a tekum of
  each standard width occupies.
- word2/word3 — through memory and register pairs (01, 1.10 [DEFERRED]);
  passing as an adjacent pair — the proposal [TBD].

## 4.10. What is not here

- Error codes and the syscall ABI — 05-syscalls.md.
- The physics of execution — 06-vm.md.
- Dynamic linking — it is absent in 08, 8.8, as well.

## 4.11. Decision registry (brief)

| Decision | Why |
|---|---|
| R23 callee-saved, frames nest | One contiguous arithmetic-stack region; the same write check covers the nesting (4.3) |
| A prologue of DEC/STORE | PUSH addresses only the arithmetic stack; saving goes through general instructions (4.6) |
| Stack arguments — cleaned by the caller | A variadic form [DEFERRED] stays simpler; the callee knows its entrance exactly (4.4) [TBD] |
| A string — two slots | A value of the language with a length, no terminator (4.7) [TBD] |
| Structures ≤ 4 words in registers | A larger file than S-32's — a higher limit; 5+ — the hidden pointer (4.8) [TBD] |
| Local offsets — through registers | No offset field in LOAD; a prefixed variant is the candidate (4.6) [DEFERRED] |
