# 02. Instructions of S-32

Status: level 1–2 (contract).
Scope: the instruction format, the encoding of registers and opcodes,
the semantics of every instruction, the addressing of jumps, the service
instructions of the VM.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 2.1. General

- **40 instructions**: 24 base, 16 extended — facts of the spec. Of them,
  **37 are active**: ADC and SBB are deferred (they wait for the flags,
  and the flags are not foreseen — a dead reserve in effect, their
  opcodes are held for them), JOV is moved to the reserve (2.8: without
  the V flag it has no source of data).
- **64 opcodes**, the values 0…63. The slots 0…39 are laid out per the
  source's list; JMPR and CALLR are added from the reserve (2.7); the
  reserve — 33 and 42…63 [TBD — the divergence from the source's count
  "24 reserved" is named and justified in 2.7 and 2.8].
- An invalid opcode (a value from the reserve) → **E** — unlike S-T-27,
  where an invalid opcode is impossible: there all 27 opcodes are taken;
  here a reserve exists and must behave determinately (00, 0.5).

## 2.2. The instruction format

The format is fixed — 32 bits, a fact of the spec:

| Field | Bits | Meaning |
|---|---|---|
| opcode | 6 | the values 0…63 (2.3) |
| rd | 5 | the destination register, 0…31 |
| rs1 | 5 | source register 1 |
| rs2 | 5 | source register 2 |
| ext | 11 | extension: an immediate or an offset |

- A register is encoded in 5 bits, the values 0…31; the register index and
  the field coincide one to one (01, 1.1).
- **The extension is signed, one interpretation for all instructions:** an
  11-bit two's-complement value, −1024…+1023. In LOADI — an immediate, in
  jumps — an offset, elsewhere — 0. One interpretation of the field is
  transparency (00, 0.4): the field does not change meaning from
  instruction to instruction.
- **Unused fields are zeros.** A field outside an instruction's format
  must carry 0; a violation → **E**. Rationale: the strict rule catches
  corrupted code at decode time, not through murky consequences of
  execution; the alternative "ignore the extra" hides assembler bugs
  (00, 0.4).

## 2.3. The opcodes

Base (24):

| No. | Instr. | No. | Instr. | No. | Instr. | No. | Instr. |
|---|---|---|---|---|---|---|---|
| 0 | ADD | 6 | DEC | 12 | LOAD | 18 | JZ |
| 1 | SUB | 7 | AND | 13 | STORE | 19 | JNZ |
| 2 | MUL | 8 | OR | 14 | LOADI | 20 | CALL |
| 3 | DIV | 9 | XOR | 15 | PUSH | 21 | RET |
| 4 | NEG | 10 | NOT | 16 | POP | 22 | CMP |
| 5 | INC | 11 | MOV | 17 | JMP | 23 | HALT |

Extended (16):

| No. | Instr. | Status | No. | Instr. | Status |
|---|---|---|---|---|---|
| 24 | MOD | active | 32 | JNEG | active |
| 25 | ADC | [DEFERRED] — waits for C | 33 | JOV | to the reserve (2.8) |
| 26 | SBB | [DEFERRED] — waits for C | 34 | NOP | active |
| 27 | SHL | active | 35 | SWAP | active |
| 28 | SHR | active | 36 | CLZ | active |
| 29 | LOADB | active | 37 | CTZ | active |
| 30 | STOREB | active | 38 | POPCNT | active |
| 31 | JPOS | active | 39 | REV | active |

From the reserve (42…63):

| No. | Instr. | Meaning |
|---|---|---|
| 40 | JMPR | an indirect jump: pc = Rd (2.7) |
| 41 | CALLR | an indirect call: the return address onto the stack, pc = Rd (2.7) |

The reserve after the layout — slots 33 and 42…63. The table is canonical
by definition: it is the spec.

## 2.4. Arithmetic

- All values are signed, two's complement; the sign is the senior bit.
- **Overflow is a defined wrap**, not an error: the result is the low 32
  bits of the sum/difference/product, read as signed.
- **Overflow detection** for ADD, SUB, NEG, INC, DEC — through the XOR of
  the operands' signs (a documented condition, programmatic, without a
  status register). For MUL and DIV the XOR-of-signs formula is unreliable
  (an overflow of the low bits may leave the sign intact); MUL overflow is
  detected by library means (the senior half via shifts/division), DIV —
  only the case INT_MIN / −1 (2.5). The wrap is defined always — there is
  no undefined behavior (00, 0.5).
- **DIV Rd, Rs** — Rd = Rd / Rs, truncating toward zero (as in C).
  Division by zero → **E**. The case INT_MIN / −1 — a wrap into INT_MIN,
  the overflow is detectable programmatically (a check of the pair).
- **MOD Rd, Rs** — Rd = Rd mod Rs; the remainder's sign is the dividend's
  sign (consistent with truncation toward zero: (a/b)*b + a mod b = a).
  Division by zero → E.
- **ADC/SBB** — deferred (2.3): they need the C flag, and the flags are
  reserved and not foreseen. Carry is not cheaply expressible in the base
  set — that is the very reason ADC/SBB exist as a reserve; the source's
  phrase "carry — through COND" is read as a future mechanism should the
  flags appear [TBD].

## 2.5. Memory

- **The addressing unit is the byte.** LOADB/STOREB exist as facts of the
  spec — sub-word access demands byte addressing; a word occupies 4
  consecutive bytes, Big-Endian (the senior byte at the junior address).
  The divergence from the source's "cells" is named: cells here are bytes
  [TBD — the layout and numbers — 03].
- **LOAD Rd, Rb, Ro** — Rd = memory[Rb + Ro], the address is aligned to 4;
  an alignment violation → E. Rationale: alignment is the RISC standard
  and settles the word order within a word; unaligned access is expressible
  through LOADB, should it be needed.
- **STORE Rval, Rb, Ro** — memory[Rb + Ro] = Rval; the same alignment.
- Absolute addressing — through R0: `LOAD Rd, R0, Rs` — memory[Rs]
  (01, 1.2).
- **LOADB Rd, Rb, Ro** — Rd = the sign-extended byte memory[Rb + Ro]: an
  8-bit value sign-extended to 32 bits. Rationale: the language's byte
  types are signed (01, 1.7); an unsigned read is expressible by a mask
  (AND with 0x000000FF — the constant is built per 2.9).
- **STOREB Rval, Rb, Ro** — memory[Rb + Ro] = the low byte of Rval.
- **Halfword access** — from the reserve, should a reason appear:
  LOADH/STOREH [DEFERRED]. Two opcodes for the byte are already taken;
  giving them a second meaning (a size by field) would be magic (00, 0.4).

## 2.6. The stack: PUSH, POP, CALL, RET

- **PUSH Rs** — a pre-decrement: SP = SP − 4; memory[SP] = Rs.
- **POP Rd** — Rd = memory[SP]; SP = SP + 4.
- **CALL addr** — SP = SP − 4; memory[SP] = the address of the next
  instruction; pc = pc + addr (the ext offset, 2.7).
- **CALLR Rt** — the same, pc = Rt (a full 32-bit address).
- **RET** — pc = memory[SP]; SP = SP + 4.
- RET with an empty stack (SP = the upper bound of the stack region) → E
  [TBD — the bound and the initial values — 03].
- The byte order on the stack — Big-Endian, as in memory (2.5).

## 2.7. The addressing of jumps

- **JMP, JZ, JNZ, CALL** — a **relative** offset: pc = pc + ext, ext — a
  signed 11-bit value (−1024…+1023 instructions). Rationale: relative
  addressing survives code relocation (the linker stitches offsets once),
  and it covers within-function jumps — the common case; this is the same
  decision I recommend for the open question of S-T-27 (2.8, absolute
  versus relative) — for the same reasons.
- **JMPR Rd / CALLR Rt** — indirect jumps by a full 32-bit address in a
  register. The rationale for taking them from the reserve: function
  pointers and far calls are a real need; a full address cannot fit in an
  instruction (the fixed format, 00, 0.3), and the pair "LOADI + shift +
  OR" builds an address in a register — one then jumps by it. The reserve
  exists for extensions; the divergence from the source's "24 reserved"
  is named [TBD].
- **Building a full address in a register** — an idiom from the base set
  (chunks of 11 bits):

  ```
  LOADI Rd, c3          ; the senior chunk
  LOADI Rt, 22
  SHL  Rd, Rd, Rt
  LOADI Rs, c2          ; the middle chunk (as a signed addend — the wrap is correct)
  LOADI Rt, 11
  SHL  Rs, Rs, Rt
  OR   Rd, Rd, Rs
  LOADI Rs, c1          ; the junior chunk
  ADD  Rd, Rd, Rs
  ```

- Direct JMP/CALL — for short distances (loops, within-function branches);
  the indirect JMPR/CALLR — for the far ones. Three mechanisms — as in
  S-T-27 (direct, indirect through a register, through a table); a branch
  table is not needed in S-32: B was born there of the ternary PSR −/0/+,
  while a three-way switch in the binary world compiles into a chain of
  comparisons or a table in data with JMPR.

## 2.8. CMP, COND, the branches

- **CMP Ra, Rb** — the sole writer of COND (R16): COND = −1 (Ra < Rb),
  0 (equal), +1 (Ra > Rb); rd = R0.
- **JZ** — COND = 0; **JNZ** — COND ≠ 0; **JPOS** — COND > 0; **JNEG** —
  COND < 0. All four — by the ext offset (2.7).
- **JOV — moved to the reserve.** Rationale: JOV demands the V flag or
  other saved overflow state; there are no flags and none are foreseen
  (the user's clarification), and storing overflow in COND would conflate
  two semantics of one register (a comparison result versus a flag): a
  write by arithmetic would make CMP no longer the sole source. Opcode 33
  is held for JOV, should the flags ever appear [TBD — the divergence from
  the source is named].
- Arithmetic does not write COND — otherwise "CMP is no longer the sole
  source" (01, 1.4).

## 2.9. The other instructions

- **NEG Rd, Rs** — Rd = −Rs; NEG(INT_MIN) wraps into INT_MIN
  (detectable). **NOT Rd, Rs** — Rd = ~Rs (a bitwise negation).
- **INC Rd, Rs** — Rd = Rs + 1; **DEC Rd, Rs** — Rd = Rs − 1; the
  assembler's sugar: `INC Rd` = `INC Rd, Rd`.
- **SHL Rd, Rs, Rt** — Rd = Rs << (Rt mod 32); **SHR Rd, Rs, Rt** —
  Rd = Rs >> (Rt mod 32), an **arithmetic shift** — the sign is
  preserved. The mask's rationale: any Rt yields a defined result — no
  undefined behavior. The rationale for the arithmetic SHR: it is the only
  right shift in the set, and the language's integers are signed — the
  shift must serve division by powers of two; a logical shift is
  expressible by a mask. The reading "SHR = logical" is not set by the
  source — should it have meant a logical one, the divergence is named
  [TBD].
- **SWAP Rd, Rs** — an exchange of values.
- **CLZ Rd, Rs** — the count of senior zeros; **CTZ** — of junior ones;
  **POPCNT** — the count of ones; **REV** — a bit reversal. The bit
  operations treat the word as a bit pattern — signedness is inapplicable.
- **LOADI Rd** — Rd = ext, sign-extended (−1024…+1023).
- **NOP** — nothing; every field but the opcode is zero.
- **HALT** — the VM stops; the fields are zeros.
- Moves between any registers, including R16 (COND) and R30/R31 — are
  legal (01, 1.2, 1.4).

## 2.10. The service instructions of the VM

ADDR, EQ, NE, LT, GT, LE, GE, SYSCALL, PRINT, PRINT_STR — service
instructions of the S-32 VM, **not part of the architectural set**:
some are emulations (EQ through SUB + JZ), some are built-ins (SYSCALL,
PRINT). The mark "service" is mandatory in every list and listing. The
service instructions' opcode space lies outside 0…63: the assembler never
emits them from Sierp sources; their encoding is the VM's business
[TBD].

## 2.11. What is not here

- Syscalls and their numbers — 05-syscalls.md.
- The memory layout and the initial values — 03-memory.md.
- The VM's service opcode space — the VM's business (2.10).
- The flags Z/C as implemented — reserved, not foreseen (00, 0.5; the
  user's clarification).

## 2.12. Decision registry (brief)

| Decision | Why |
|---|---|
| The format 6+5+5+5+11, the extension signed | A fact of the spec; one interpretation of the field — transparency (2.2) |
| Unused fields are zeros, else E | Catches corrupted code at decode (2.2) |
| Relative jumps, ±1024; JMPR/CALLR from the reserve | A full address does not fit an instruction; the reserve exists for this (2.7) [TBD] |
| Overflow — a defined wrap, detectable | Two's complement; "no UB" demands a defined result (2.4) |
| DIV toward zero, MOD with the dividend's sign | The pair's consistency; the standard semantics (2.4) |
| Division by zero → E | The only defined variant (2.4) |
| SHR — arithmetic | The sole right shift serves signed integers (2.9) [TBD] |
| LOADB — sign extension | The language's bytes are signed (2.5) |
| JOV — to the reserve | Without the V flag there is no source of data; COND must not be conflated with a flag (2.8) [TBD] |
| ADC/SBB — deferred | They wait for the C flag; the flags are not foreseen (2.3) |
| Service — outside the set | The mark is mandatory; mixing is inadmissible (2.10) |
