# 03. Memory of S-T-27

Status: level 1–2 (contract).
Scope: the memory layout, the addressing unit, the stacks, the initial
values, the behavior at the bounds.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 3.1. General

- Memory is a linear space of cells, addressed by the sum of two registers
  (LOAD/STORE, 02, 2.7). The flexible address form (from one trit to the
  word) is a property of the address as a value; in instructions the limits
  of 02, 2.2 apply.
- Behavior at the memory bounds is R (a runtime error), not "garbage" —
  the proposal of 00, 0.5 [TBD — to be fixed here and in 06].
- There is no hardware bounds-checking by default — except for the checks
  listed here (00, 0.4): the check "the address is within memory" and the
  check "the stacks have not collided" are the only execution-time checks.
  This is not magic but determinacy: without them, the memory bounds and
  the stack collision would yield the undefined behavior forbidden by 0.5.

## 3.2. The addressing unit

- A memory cell is **one word, 27 trits** [TBD — to be aligned with the
  VM]. Addresses are in cells, not in trits.
- No sub-word access exists in the base set: LOADB/STOREB exist in S-32
  and are absent from the S-T-27 set (02, 2.10). String characters and
  other small values occupy a whole word [TBD — convenience over economy,
  consistent with 08, 8.1].
- PUSH/POP move the pointers by one cell (02, 2.7).

## 3.3. The layout

The proposed layout [TBD — to be aligned with the VM]. All boundaries are
taken from powers of three; the whole memory is exactly 3^12 = 531,441
trits.

| Region | Cells | Size | Meaning |
|---|---|---|---|
| 0…242 | 243 (3^5) | reserved | VM service data, vectors |
| 243…2429 | 2,187 (3^7) | string literals | string_literals_base = 243 |
| 2430 | 1 | heap_top_addr | the cell — the top of the string heap |
| 2431…18953 | 16,523 | the string heap | string_heap_base = 2431, grows up |
| 18954…19682 | 729 (3^6) | the stacks | the arithmetic and the system one |

- **memory_size = 19,683 cells (3^9).** The number is chosen not by
  accident: 3^9 = 19,683 — and that is exactly the range of a nyte address
  (an address in 9 trits, the values 0…19,682). A nyte address covers the
  whole memory; a program fitting into the addr9 range loses no
  addressability (00, 0.8).
- **The string heap** grows up from string_heap_base; its top is bounded
  by the sole of the arithmetic stack (18954). Heap overflow — the heap
  overflow signal (05).
- **heap_top_addr** — the cell holding the current heap top; the value is
  the address of the first free cell. There is no concurrent access; the
  update semantics — 06 [TBD].
- **The code.** The code lives outside this address space — in the VM's
  own code space (06, 6.3); LOAD/STORE do not address it. This section's
  layout describes data and stacks only.
- The reserve 0…242: its contents are the VM's business (vectors, service
  cells, the addresses of syscall handlers — 05); no architectural
  instruction addresses it implicitly [TBD].

## 3.4. The stacks

The two stacks (00, 0.7) live in one region, 18954…19682, and grow toward
each other:

- **The system stack** (R24): the top is 19682; R24 = 19,683 at start;
  PUSH decrements R24, then writes (grows down). The return address of
  CALL, the call frames.
- **The arithmetic stack** (R23): R23 = 18,954 at start; PUSH decrements
  R23, then writes (grows down). The working area of computation, the
  operands of PUSH/POP.
- The direction of growth is downward, for both [TBD — fixed by this
  section, or amended].
- **A stack collision → R** [TBD — proposal]: if R23 = R24, any write to
  either stack is a runtime error. Together with the heap: a heap that has
  grown up to R23 is R as well. A single check on write covers all three
  bounds (heap/arithmetic/system), because all three grow toward each
  other.
- The separation is of Forth lineage (00, 0.7): arithmetic does not
  corrupt a call frame; calls do not depend on computation depth. The
  price: two bounds instead of one — and they are covered by the same
  single write check.

The agreement on what CALL pushes onto the system stack and how the frame
is arranged relative to R25 — 04-abi.md [TBD].

## 3.5. The initial values

| Register | Initial value | Comment |
|---|---|---|
| R23 | 18,954 | the top of the arithmetic stack |
| R24 | 19,683 | the top of the system stack (pre-decrement) |
| R25 | R24 | FP = the top of the system stack; the main frame |
| R26 | 0 | GP; initialized by the loader; the loader may overwrite it (01, 1.7) |
| PSR | 0 | the proposal of 01, 1.8 |

The program must consider valid only these values and the initial values
of the arguments; the other registers are undefined at start [TBD —
transparency demands either an explicit "nondeterministic" or an explicit
list; the list is the proposal].

## 3.6. Behavior at the bounds

- Access by an address outside 0…19,682 → **R** (3.1; the proposal of
  00, 0.5).
- Address arithmetic overflow (Ra + Rb out of range) → R.
- A stack collision (R23 = R24 on write) → R.
- A heap that has reached R23 → R (the heap overflow signal, 05).
- A return by RET with an empty system stack (R24 = 19,683 at RET) → R
  [TBD — proposal; to be fixed in 06].

Each of these errors is defined behavior (0.5): the implementation must
raise R; silent execution is inadmissible.

## 3.7. What is not here

- The frame agreements and register preservation — 04-abi.md.
- Error codes and syscalls — 05-syscalls.md.
- The execution and the physical representation of memory in the VM —
  06-vm.md.
- The encoding of memory in files — 08-formats.md.

## 3.8. Decision registry (brief)

| Decision | Why |
|---|---|
| A cell = a word (27 trits) | No sub-word access in the set; simplicity (3.2) |
| memory_size = 3^9 cells | A nyte address covers the whole memory; the whole memory is 3^12 trits (3.3) |
| The stacks grow toward each other | One write check covers the heap and both stacks; a collision is R (3.4) |
| The bounds are R | The only variant consistent with "no UB" (0.5) (3.6) |
| Two bounds instead of one | The price of two stacks; offset by the same check (3.4) |
