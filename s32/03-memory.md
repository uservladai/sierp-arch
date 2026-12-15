# 03. Memory of S-32

Status: level 1–2 (contract).
Scope: the memory layout, the addressing unit, the stack, the initial
values, the behavior at the bounds.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 3.1. General

- Memory is a linear space of bytes, addressed by the sum of two registers
  (LOAD/STORE, 02, 2.5); an address is a 32-bit value, living in a
  register (01, 1.7).
- The addressing unit is the byte (02, 2.5); a word occupies 4 consecutive
  bytes, Big-Endian. The source's "cell" is a byte here: the divergence is
  named and resolved in favor of LOADB/STOREB.
- Behavior at the bounds — **E** (a runtime error), not "garbage"
  (00, 0.5).
- There is no hardware bounds-checking by default — except two checks
  (00, 0.4): "the address is within memory" and "the stack has not met
  the heap" are the only execution-time checks. Without them the bound
  and the collision would yield the undefined behavior forbidden by 0.5.

## 3.2. The addressing unit

- A memory cell is one byte. Addresses are in bytes.
- Sub-word access — LOADB/STOREB (02, 2.5): LOADB reads a byte with sign
  extension, STOREB writes the low byte. There is no halfword access in
  the set (LOADH/STOREH — [DEFERRED], 02, 2.5).
- LOAD/STORE are aligned to 4 (02, 2.5); an alignment violation → E.
- PUSH/POP move SP by 4 bytes (02, 2.6).

## 3.3. The layout

The numbers are facts of the spec; where a divergence exists, it is
named. The whole memory is exactly 8,192 bytes (2^13); the source's
numbers are decimal-round (300, 4000, 8192), not powers of two — fixed as
they stand.

| Region | Bytes | Size | Meaning |
|---|---|---|---|
| 0…299 | 300 | reserved | VM service data, vectors |
| 300…3999 | 3,700 | string literals | string_literals_base = 300 |
| 4000 | 1 | heap_top_addr | the cell — the top of the string heap |
| 4001…7935 | 3,935 | the string heap | string_heap_base = 4001, grows up |
| 7936…8191 | 256 | the stack | grows down from 8192 |

Three divergences from the source, all named:

- **The upper bound of the literals.** "300…4000" with an inclusive upper
  bound would occupy cell 4000 as well — and that cell is heap_top_addr
  by the spec. Read as 300…3999 (3,700 bytes); cell 4000 — heap_top_addr,
  separately.
- **string_heap_base.** The source names 4100, but then 99 bytes,
  4001…4099, hang without purpose. The proposal: string_heap_base = 4001,
  the heap right behind heap_top_addr; no cell is lost [TBD — the
  divergence from the source's 4100 is named; the alternative — keep
  4100 and declare 4001…4099 a VM reserve].
- **The initial SP.** "Grows down" with "SP = stack_base = 7936" is
  incompatible: a stack growing down from 7936 would run into the heap.
  The consistent reading: stack_base = 7936 is the **lower bound** of the
  stack region, and the initial SP lies past the upper bound —
  **SP = 8192**, with a pre-decrement (02, 2.6: PUSH is pre-decrement).
  Mirrored from S-T-27 (there R24 = 19,683 over the region 18954…19682)
  [TBD — the divergence from the source is named].

- **memory_size = 8,192 bytes.** The stack — 256 bytes = 64 words: little
  for everything, enough for the MVP; scaling — by the memory_size
  parameter [TBD — growth of memory: a VM launch parameter? a separate
  constant?].
- **The string heap** grows up from string_heap_base; its top is bounded
  by the stack's stop bound (7935). A collision with SP — E (3.4).
- **heap_top_addr** — the byte at address 4000; the value is the address
  of the heap's first free byte. The initial value — 4001 [TBD — follows
  the heap-base decision].
- **The reserve 0…299**: its contents are the VM's business (vectors,
  service cells); architectural instructions address it like the rest of
  memory — programmatic access is possible, no contract on the contents
  [TBD — unlike S-T-27, where the syscall table lives in the reserve; in
  S-32 a syscall is a VM instruction, no table is needed].
- **The code.** The code section does not live in this layout — the code
  is loaded by the VM outside the data address space, mirroring the
  S-T-27 decision (S-T-27, 06, 6.3) [TBD — for S-32 the decision is made
  in 06; this section's layout describes data and the stack only].

## 3.4. The stack

- One stack (00, 0.6), the region 7936…8191, growing down from 8192.
- **PUSH** — pre-decrement: SP = SP − 4, then a write (02, 2.6); **POP** —
  a read, then SP = SP + 4.
- The return address of CALL, call frames — in the same stack.
- **A collision with the heap → E**: any write to the stack while
  SP ≤ the heap's current top is a runtime error; a heap that has grown
  to SP is E as well. One write check covers both bounds — all grow
  toward each other.
- The price of one stack versus two: arithmetic and frames share one
  region; the call depth depends on the computation depth. Acceptable
  for the MVP; the two-stack model returns if a reason appears
  [DEFERRED, 00, 0.6].

The agreement on what CALL pushes onto the stack and how the frame is
arranged relative to FP — 04-abi.md.

## 3.5. The initial values

| Register | Initial value | Comment |
|---|---|---|
| R0 | 0 | the hardware zero — always (01, 1.2) |
| SP (R31) | 8,192 | past the stack's upper bound; pre-decrement [TBD — see 3.3] |
| FP (R30) | SP | a fact of the spec: "initialized to the same value" (3.3) |
| COND (R16) | 0 | a proposal; mirrored from PSR = 0 in S-T-27 [TBD] |
| the rest R1…R29 | undefined | transparency: an explicit "nondeterministic," not a list [TBD] |

A program must consider valid only the values listed and the initial
values of the arguments; the other registers are undefined at start.
Reading an undefined register is not an error — it is defined behavior
with accidental contents [TBD — the alternative: the loader explicitly
zeroes all registers; for the MVP — the list in the table].

## 3.6. Behavior at the bounds

- Access by an address outside 0…8191 → **E** (3.1).
- An alignment violation of LOAD/STORE → E (02, 2.5).
- A stack-heap collision (a write while SP ≤ the heap's top) → E (3.4).
- A heap that has reached the stack's stop bound → E; in the source this
  is delivered as a signal from __str_concat (syscall 14) — the signal's
  channel and the check's level (the library or the VM) — 05 [TBD].
- RET with an empty stack (SP = 8,192 at RET) → E [TBD — a proposal; to
  be fixed in 06].

Each of these errors is defined behavior (0.5): the implementation must
raise E; silent execution is inadmissible.

## 3.7. What is not here

- The frame agreements and register preservation — 04-abi.md.
- Syscalls — 05-syscalls.md (in S-32 a syscall is a VM instruction, not a
  table).
- The execution and the physical representation of memory in the VM —
  06-vm.md.
- The encoding of memory in files — 08-formats.md.

## 3.8. Decision registry (brief)

| Decision | Why |
|---|---|
| The addressing unit is the byte | LOADB/STOREB are facts of the spec; sub-word access demands bytes (3.2) |
| memory_size = 8,192 bytes | A fact of the spec (2^13); the numbers are decimal-round — fixed as they stand (3.3) |
| Literals 300…3999, heap_top_addr = 4000 | "300…4000" inclusive conflicts with cell 4000; read as 300…3999 (3.3) [TBD] |
| string_heap_base = 4001 | Removes the source's 99 bottomless bytes; the divergence from 4100 is named (3.3) [TBD] |
| SP = 8,192, pre-decrement | "SP = stack_base = 7936" is incompatible with "grows down"; the consistent reading (3.3) [TBD] |
| A stack-heap collision — E | One write check covers both bounds (3.4) |
| The bounds are E | The only variant consistent with "no UB" (0.5) (3.6) |
