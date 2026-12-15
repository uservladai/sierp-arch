# 05. Syscalls of S-32

Status: level 1–2 (contract).
Scope: the syscall mechanism, the approved VM S-32 codes, heap overflow,
the contract between a program and the execution environment.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 5.1. General

- A syscall in S-32 is the **SYSCALL instruction of the S-32 VM**, not an
  address in a table: the difference from S-T-27 is fundamental (there,
  a syscall is a contract through the reserved region, S-T-27, 05; here —
  a built-in service instruction, 00, 0.7; 02, 2.10). SYSCALL is not part
  of the architectural set; its encoding and the passing of its number
  are the VM's business [TBD].
- The specifics are conditioned by the target platform (a fact of the
  spec): on a native backend for x86_64 Linux — the Linux syscalls (read,
  write, mmap, munmap, exit) with other numbers; the S-32 VM is an
  implementation of the architecture, the native backend — Linux x86_64.
  This section describes the S-32 VM; the native numbers lie outside this
  contract.
- A syscall's arguments — R1, R2, … per the ABI agreement (04, 4.2); the
  result — R1. For instructions without a result, R1 after the call is
  the status code: 0 — success, a negative value — an error code
  [TBD — mirroring S-T-27, 05; the source defines no error codes].

## 5.2. The approved codes of the S-32 VM

Facts of the spec:

| No. | Name | Arguments | Result | Meaning |
|---|---|---|---|---|
| 1 | print_int | R1 = the value | R1 = 0 or an error code | printing an integer |
| 2 | halt | — | — | the VM stops |
| 3 | putchar | R1 = a character | R1 = 0 or an error code | printing a character |
| 4 | read_int | — | R1 = the integer read | reading an integer from the input stream |
| 6 | nop | — | — | nothing |
| 7 | flush | — | R1 = 0 or an error code | flushing the output buffer |
| 8 | read_char | — | R1 = the character | reading a character |
| 11 | read_line | R1 = ptr, R2 = len | R1 = the length read or an error code | reading a string into a buffer |
| 14 | heap overflow | — | — | an error signal from __str_concat (5.4) |
| 15 | print_str | R1 = ptr, R2 = len | R1 = 0 or an error code | printing a string (ptr, len — a fat pointer, 04, 4.4) |

- **The numbering with holes is a fact of the spec.** Codes 5, 9, 10, 12,
  13 are undefined; the holes are neither compacted nor reused [TBD —
  reusing the holes for new syscalls: as a reason appears].
- Codes 16–19 are free; **the network syscalls 20–28 are [DEFERRED]**
  (complexity/priority), a fact of the spec.
- Codes above 28 — reserve.

## 5.3. The duplicates of the architecture and the VM

- **halt (2) versus HALT** (the architectural instruction, 02, 2.3): the
  effect is identical — the execution stops. The duplicate is named: HALT
  is the architectural path, halt is the VM's path; for the MVP both
  exist, the divergence is not removed [TBD — keep both? drop halt from
  the table?].
- **nop (6) versus NOP** (02, 2.9): the same case [TBD — together with
  halt].
- The rationale for keeping both paths: the VM's service instructions and
  the VM's syscalls are one implementation layer; the code table is its
  contract, not the architecture's. A duplicate is harmless if the
  "service" mark is maintained (00, 0.7).

## 5.4. heap overflow (code 14)

- **The essence** (a fact of the spec): an error signal from
  __str_concat — the heap's check lives in the string library, not in the
  VM. The difference from S-T-27 is fundamental: there, a heap overflow
  is the environment's signal with a default R handler (S-T-27, 05, 5.4);
  here — a code in the syscall table, and its "invocation" is not a
  service request but the delivery of an error [TBD — the delivery
  mechanics: does the VM pass control to code 14? does the library call
  SYSCALL 14?].
- **The proposed mechanics**: the VM checks the stack-heap collision on
  every write (03, 3.4) — its duty under "no UB"; upon a collision the
  VM raises E directly, without code 14's mediation. Code 14 remains the
  channel of the **library's** check: __str_concat reads heap_top_addr
  (03, 3.3) before a concatenation and calls SYSCALL 14 when its check
  fires before the hardware bound. Two levels of checking are not
  duplication: the library's is earlier and softer (a controllable
  message), the hardware's — the guaranteed backstop [TBD — whether this
  agrees with the source's intent].
- **The default handler** — E: the program stops with a heap overflow
  diagnostic; handler overriding is not provided (unlike S-T-27)
  [TBD].

## 5.5. The program-to-environment contract

- A program uses only the codes of 5.2; other values of the SYSCALL
  number are undefined at the VM's level, not the architecture's:
  SYSCALL is not an architectural instruction, and its contract — 06
  [TBD].
- The environment must deliver E on: the memory bounds and alignment
  (03, 3.6), division by zero (02, 2.4), the stack-heap collision
  (03, 3.4), RET with an empty stack (03, 3.6). The full list of
  diagnostics — 06.
- What E prints, and in what form, is the environment's business; the
  contract is the fact of a stop with a diagnostic (00, 0.4).
- The encoding and the print format of print_int/print_str — the VM's
  business [TBD — the signed decimal representation as a minimum].

## 5.6. What is not here

- Files, directories, a POSIX environment — [DEFERRED].
- The network syscalls (20–28) — [DEFERRED], a fact of the spec.
- Multiprocessing, interrupts, timers — [DEFERRED].
- A syscall table in memory — S-32 has none: a syscall is a VM
  instruction, not an address in the reserve (5.1; 03, 3.3 — the reserve
  holds no table).

## 5.7. Decision registry (brief)

| Decision | Why |
|---|---|
| A syscall — a VM instruction, not a table in memory | A fact of the spec: SYSCALL is a service instruction; the reserve holds no table (5.1) |
| The numbering holes are preserved | A fact of the spec; reuse — as a reason appears (5.2) [TBD] |
| The arguments in R1…, the status/error in R1 | Mirroring the ABI and S-T-27; the source defines no error codes (5.1) [TBD] |
| halt/nop — the architecture's duplicates, kept | A duplicate is harmless under the "service" mark; the divergence is named (5.3) [TBD] |
| heap overflow: the VM — the E backstop, code 14 — the library's channel | "A signal from __str_concat" is a fact of the spec; two check levels — earlier and guaranteed (5.4) [TBD] |
| The network 20–28 — deferred | A fact of the spec (5.2) |
