# 02. Instructions of S-T-27

Status: level 1–2 (contract).
Scope: the instruction set, formats, encoding, and the semantics of every
instruction.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 2.1. General properties

- A register model: 27 general-purpose registers R0…R26, plus the separate
  PSR and B. Register roles — 01-registers.md.
- All instructions operate on words (27 trits) and addresses. Floating point
  (tekum) is absent from the base set: tekum values travel through words,
  and tekum arithmetic is a compiler library or VM intrinsics [DEFERRED] —
  the decision lives in 06-vm.md.
- The format is variable. The minimal instruction is 9 trits, the maximum
  is the architecture's word, 27 trits.
- Trits within an instruction go from senior to junior (Big-Endian).

## 2.2. Formats

- **Short (9):** opcode (3) | field1 (3) | field2 (3).
- **Extended (12):** opcode (3) | destination (3) | source1 (3) | source2 (3).
- **15-trit (TSEL/SUM3):** opcode (3) | four fields of 3 trits each.
- **With an address (3+N):** opcode (3) | an address of N trits. The limit:
  3+N ≤ 27, that is, N ≤ 24.
- **Prefixed:** a prefix opcode (3) + any of the forms above. Prefix+short
  = 12, prefix+extended = 15, prefix+15-trit = 18, prefix+address:
  3+3+N ≤ 27, that is, N ≤ 21.

A field of 3 trits encodes the values 0…26 — exactly 27 combinations,
exactly 27 registers. A register index and a 3-trit field coincide one to
one; the field admits no other values.

A direct address of 27 trits (the full word) fits into no instruction
format: 3+27 = 30 > 27, with a prefix 6+27 = 33 > 27. The full address is
reached indirectly: through a register (JMP Rn) or through a memory table
(JMPB). This is a consequence of the word size, not a separate decision.

## 2.3. Opcode encoding

An opcode is 3 trits: 3^3 = 27 values, all occupied by the base
instructions. Extension goes only through the prefix mechanism (2.9);
HALT is the first prefix.

The proposed layout [TBD — to be aligned with the VM; there must be exactly
one canonical table]:

| Opcode | Instruction | Opcode | Instruction | Opcode | Instruction |
|---|---|---|---|---|---|
| 0 | ADD | 9 | TINV | 18 | JMP |
| 1 | SUB | 10 | SUM3 | 19 | JZ |
| 2 | MUL | 11 | TSEL | 20 | JNZ |
| 3 | DIV | 12 | MOV | 21 | JPOS |
| 4 | NEG | 13 | LOAD | 22 | JNEG |
| 5 | INC | 14 | STORE | 23 | CALL |
| 6 | DEC | 15 | LOADI | 24 | RET |
| 7 | TMIN | 16 | PUSH | 25 | CMP |
| 8 | TMAX | 17 | POP | 26 | HALT |

## 2.4. Semantics. General rules

- **Every instruction is defined for every admissible input** (0.5): the
  result may be a value, a saturation, or a runtime error (R) — never
  "anything".
- **Arithmetic overflow → R** [TBD — the decision is to be confirmed;
  saturation, the alternative, is rejected as non-integer]. A word
  operation's result outside the range ±3,812,798,742,493 is a runtime
  error.
- **Access beyond the memory bounds → R** (the proposal from 0.5; to be
  fixed in 03 and 06).
- An illegal encoding (for instance, DIV with Rd = R26 in hand-written
  code) → R. The compiler filters out such encodings at compile time.

## 2.5. Arithmetic (7)

All operations on words, balanced ternary arithmetic with carries between
digits.

- **ADD Rd, Rs1, Rs2** (12): Rd = Rs1 + Rs2. Overflow → R.
- **SUB Rd, Rs1, Rs2** (12): Rd = Rs1 − Rs2. Overflow → R.
- **MUL Rd, Rs1, Rs2** (12): Rd = Rs1 × Rs2. Overflow → R.
- **DIV Rd, Rs** (12: rd, rs, reserved 000): Rd — the quotient, Rd+1 —
  the remainder. The pair Rd, Rd+1 — the registry's decision (01/00): all
  27 registers are allocated, there is no spare register to spend on a
  remainder; Rd = R26 is forbidden (Rd+1 does not exist) — a compile-time
  error, in hand-written code → R. Division by zero → R. The remainder
  carries the sign of the dividend.
- **NEG Rd, Rs** (9): Rd = −Rs. Realized as trit inversion (TINV), no
  carries; the inversion of zero yields zero.
- **INC Rd** (9: rd, reserved 000): Rd = Rd + 1. Overflow → R.
- **DEC Rd** (9: rd, reserved 000): Rd = Rd − 1. Overflow → R.

Note on NEG and TINV. On words, NEG and TINV are the same operation:
negation in a balanced ternary system is digitwise inversion. Both stay
in the set — one per semantic role (arithmetic/logic); the difference is
readability, not behavior.

## 2.6. Logical (5)

Trits as three-valued logic: −1 = false, 0 = uncertainty, +1 = true
(Kleene's line). The operations are digitwise, no carries.

- **TMIN Rd, Rs1, Rs2** (12): digitwise minimum — three-valued AND.
- **TMAX Rd, Rs1, Rs2** (12): digitwise maximum — three-valued OR.
- **TINV Rd, Rs** (9): digitwise inversion — three-valued NOT.
- **SUM3 Rd, Rs1, Rs2, Rs3** (15): Rd = Rs1 + Rs2 + Rs3 — the sum of three
  words with carry propagation. Motivation: the third operand is the carry
  for multi-word arithmetic (word2 adds as two words + a carry); three
  additions with a carry are not expressible otherwise, and a three-input
  add is the native form. Numeric min/max is composed via CMP+TSEL and does
  not enter the set.
- **TSEL Rd, Rn, Rz, Rp** (15): Rd = Rn if PSR = −; Rz if PSR = 0;
  Rp if PSR = +. The selection is by PSR — coupled with CMP; a three-way
  select is the ternary analog of a conditional move [TBD — the PSR-based
  semantics is to be confirmed].

## 2.7. Moves and memory (6)

- **MOV Rd, Rs** (9): Rd = Rs.
- **LOAD Rd, Ra, Rb** (12): Rd = memory[Ra + Rb]. The address is the sum
  of two registers; base+index addressing, with Ra = R0 giving an absolute
  address. The addressing unit, memory bounds, alignment — 03-memory.md.
- **STORE Rs, Ra, Rb** (12): memory[Ra + Rb] = Rs. The same addressing.
- **LOADI Rd, imm** (9): Rd = imm, imm — 3 trits, the range −13…+13
  (27 values = 3^3, complete). Larger constants — by Horner's scheme: the
  senior trit, then multiplication by 3 and the addition of the next trit;
  the instruction sequence is the compiler's business.
- **PUSH Rn** (9: rn, reserved 000): R23 is decremented by the addressing
  unit, the value is written to the new top of the arithmetic stack.
- **POP Rn** (9: rn, reserved 000): the value is read from the top, R23 is
  incremented. The direction of stack growth is downward [TBD, to be fixed
  in 03]; going beyond the memory bounds → R (2.4).

## 2.8. Control (9)

- **CMP Rs1, Rs2** (9): PSR = − if Rs1 < Rs2; 0 if equal; + if Rs1 > Rs2.
  Operand order: the first field is the left-hand value.
- **JZ addr** (3+N): a jump if PSR = 0.
- **JNZ addr** (3+N): a jump if PSR ≠ 0 (that is, − or +).
- **JPOS addr** (3+N): a jump if PSR = +.
- **JNEG addr** (3+N): a jump if PSR = −.
  All four — a direct address, N ≤ 24 (with a prefix, N ≤ 21).
- **JMP addr** (3+N) — direct; **JMP Rn** (9: rn, reserved 000) — indirect,
  the address from a register; the full 27-trit address — only indirectly.
- **CALL addr** (3+N) — a direct call: the return address (a word) is
  pushed onto the system stack (R24), then pc = addr. **CALL Rn** [TBD —
  proposed for symmetry with JMP Rn: calls through pointers, tables of
  functions].
- **RET** (9: 000, 000): pc = the value popped from the system stack.
- **HALT** (9: 000, 000): execution stops. When the prefix mechanism is
  introduced, HALT becomes the first prefix, and the instruction itself
  moves under the prefix (2.9).

The jump address is absolute [TBD — relative addressing (a pc offset)
remains an open question until 03/06; loops with absolute addresses work,
but require recomputation when the code is moved].

## 2.9. The prefix mechanism and prefixed instructions

A prefix is an instruction whose senior 3 trits declare an extended opcode.
The format: [prefix 3][opcode 3][operands]. Not used for the MVP; below is
the contract for the future, so that the prefix space is not occupied
accidentally.

Prefixed instructions (formats shown with the prefix):

- **TSHL Rd, Ra, Rb** (15): Rd = Ra shifted left by Rb trits, filled with
  zeros. A shift by 1 trit = ×3. Rb < 0 → R; Rb ≥ 27 → Rd = 0.
- **TSHR Rd, Ra, Rb** (15): the same to the right. A logical shift; the
  sign is not preserved (to preserve it — TINV before/after). An arithmetic
  shift is not introduced: in a balanced system the sign is defined by the
  senior non-zero trit, and fill-with-sign is redundant.
- **TXOR Rd, Rs** (12: rd, rs, reserved 000): digitwise (Rd + Rs) mod 3,
  no carry. "Addition without carry," not subtraction: subtraction is SUB.
- **BLT Ra, Rb, addr** / **BEQ** / **BGT** (12+N, N ≤ 15): a comparison of
  two registers and a jump, bypassing the PSR. Three instructions — one per
  each of the three states of comparison; "not equal" spans two states and
  is not expressible as one instruction. CMP+JZ/JPOS/JNEG remains for
  "compare once — branch repeatedly".
- **SETB Rt** (12: rt, reserved 000): B = Rt — the address of the branch
  table.
- **JMPB** (12: 000, 000): pc = B[PSR], where PSR −/0/+ → the index 0/1/2;
  the table has three entries, the entry width is variable (addrN).
  How JMPB learns the entry width — a dispute: (a) three variants of the
  instruction, (b) the width stored in B, (c) the width known to the
  compiler. No decision taken.

The concrete prefix opcodes — a dispute to be settled when prefixed
instructions are introduced; HALT as the first prefix is pinned, the rest
are not.

## 2.10. What is not here

- Register roles, calling conventions — 01-registers.md, 04-abi.md.
- The memory layout, bounds, alignment — 03-memory.md.
- Syscalls — 05-syscalls.md.
- Execution in the VM, tekum arithmetic — 06-vm.md, 07-tekum.md.
- The file encoding (TOBJ/TEXE/TBIN, one trit — one byte) — the repository
  has no section for it yet; its place [TBD — to propose 08-formats.md or
  a section in 06-vm.md].

## 2.11. Decision registry (brief)

| Decision | Why |
|---|---|
| 3 trits of opcode = 27 values, all occupied | The arithmetic of the encoding space; extension only via prefixes (2.3) |
| A register field = 3 trits, 0…26 | Exactly 27 registers; the field and the index coincide (2.2) |
| NEG ≡ TINV on words, both kept | A semantic, not behavioral, difference (2.5) |
| SUM3 — a three-input add | The third operand is the carry for word2; not expressible digitwise (2.6) |
| TSEL by PSR | Coupling with CMP; a ternary conditional select (2.6) |
| LOAD/STORE — base+index | Ra = R0 gives an absolute address; addressing through the sum of registers (2.7) |
| A direct address N ≤ 24 (≤ 21 with a prefix) | 3+N ≤ 27; the full address — via JMP Rn / JMPB (2.2) |
| Base opcodes — the proposed layout | To be aligned with the VM; one canonical table (2.3) [TBD] |
