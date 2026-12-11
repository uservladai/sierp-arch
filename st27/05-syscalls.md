# 05. Syscalls of S-T-27

Status: level 1–2 (contract).
Scope: the syscall mechanism, the syscall table, signals, the contract
between a program and the execution environment.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 5.1. General

- A syscall is a call into the runtime environment by a fixed address.
  There is no syscall instruction in the set: all 27 opcodes are occupied
  by base instructions (02, 2.3); a syscall is not an instruction of the
  architecture but a contract between a program and the environment
  (a VM or a monitor).
- The mechanism rests on the reserved region 0…242 (03, 3.3): the region's
  contents are the environment's business; a program reads them only
  through syscalls.
- Everything in this section is a proposal [TBD — to be aligned with the
  VM]; the syscall ABI of S-T-27 is not fixed in the source documents.

## 5.2. The call mechanism

The proposal [TBD — to be aligned with the VM]:

- **Cell i of the reserved region holds the address of syscall handler
  No. i.** The table degenerates into the region itself; cell 0 is
  syscall No. 0.
- The call sequence — two instructions plus the argument setup:

  ```
  LOAD Rt, R0, R1        ; Rt = memory[0 + number] — the handler's address
  CALL Rt
  ```

- The syscall number goes in R1; the arguments — R2… by the ABI agreement
  (04, 4.4) [TBD — the alternative: no number, the address is the number].
- The result goes in R1. An error — a negative code in R1 (the PSR is not
  addressable by the general instructions — 01, 1.8, so a register is the
  only currency) [TBD — to be aligned with the VM].
- Register preservation across a syscall — per the ABI of 04: a syscall is
  an ordinary callee; R7–R14, R25, R26 are saved by the handler, R23 — by
  rule 4.3, if the handler uses the arithmetic stack.

## 5.3. The base set

The proposed minimal set [TBD — to be aligned with the VM]:

| No. | Name | Arguments | Result | Meaning |
|---|---|---|---|---|
| 0 | print_word | R2 = a word | R1 = 0 or an error code | printing a word [TBD — as what] |
| 1 | read_word | — | R1 = a word | reading a word from the input stream |
| 2 | heap_alloc | R2 = the length (cells) | R1 = an address or an error code | allocation in the string heap |
| 3 | heap_free | R2 = an address | R1 = 0 or an error code | return to the heap [TBD — is it needed] |

Principles of the set:

- **Minimality.** A syscall is what the instruction set lacks and what a
  library cannot express: input-output, the heap. String operations,
  tekum arithmetic — compiler libraries (02, 2.1; 07), not syscalls.
- **No file system.** The S-T-27 environment is a VM or a monitor; files
  are [DEFERRED] until an environment that has them exists. Three syscalls
  suffice for a first program: hello world — print_word; echo — read_word
  + print_word; string concatenation — heap_alloc.
- **Printing a word.** A word is 27 trits; printed as a decimal number
  [TBD — the print format: decimal? ternary? a character?]. The minimum:
  the signed decimal representation [TBD].

## 5.4. Signals

A signal is an asynchronous or boundary event that the environment
delivers to a program by calling a handler [TBD — proposal].

- **heap overflow** (03, 3.6): the heap has grown to the arithmetic stack —
  the environment calls the signal handler from the reserved region.
  The default handler [TBD — proposal]: immediate R (the program stops
  with a heap overflow diagnostic).
- Overriding the handler — writing an address into the signal's cell
  [TBD — which cell; the number in the table].
- No other signals exist in the MVP. No interrupts, timers,
  multiprocessing: the environment is single-threaded [TBD]; everything
  else is [DEFERRED].

## 5.5. The program-to-environment contract

- A program must consider valid only the cells whose names this section
  defines; the rest of the reserved region's contents are not its business
  (03, 3.3).
- The environment must deliver R on: the memory bounds (03, 3.6), division
  by zero and overflow (02, 2.4), NaR in if (07, 7.3), an empty system
  stack at RET (03, 3.6). The full list of diagnostics — 06 [TBD].
- What R prints, and in what form, is the environment's business; the
  contract is only the fact of a stop with a diagnostic [TBD].

## 5.6. What is not here

- Files, directories, a POSIX environment — [DEFERRED].
- Multiprocessing, interrupts, timers — [DEFERRED].
- The number print format — [TBD], the proposal in 5.3.
- tekum input-output — tekum arithmetic lives in the VM (06), printing
  is a library.

## 5.7. Decision registry (brief)

| Decision | Why |
|---|---|
| A syscall is not an instruction but an address in the region | All 27 opcodes are occupied (02, 2.3); a syscall is a contract, not an instruction (5.1) |
| Cell i of the reserve — the address of handler No. i | The table degenerates into the region; two steps per call (5.2) [TBD] |
| The number in R1, the arguments in R2… | The ABI agreement is reused (5.2) [TBD] |
| An error is a negative code in R1 | The PSR is not addressable by the general instructions (01, 1.8); a register is the only currency (5.2) [TBD] |
| A minimal set: print, read, alloc | A syscall is what a library cannot express (5.3) [TBD] |
| heap overflow — a signal with a handler | A boundary event; the default is R (5.4) [TBD] |
