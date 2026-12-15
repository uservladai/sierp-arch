# 01. Registers of S-32

Status: level 1–2 (contract).
Scope: the register file, register roles, COND, the flags, the width
classes with their exact ranges.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 1.1. General

- **32 general-purpose registers R0…R31.** Each holds one word — 32 bits.
  There are no separate registers of other widths.
- **COND (R16)** — the condition register; it belongs to the file R0…R31
  and is addressed as an ordinary register. Its role is to hold the
  result of a comparison (1.4). This is a family difference: in S-T-27
  the PSR is a separate register outside the file and is not addressable;
  in S-32 COND is a register from the file. Different natures — different
  decisions, both named.
- **The flags Z (zero) and C (carry)** — not implemented, deferred; there
  are no N and V flags. Carry — through COND (1.4); the sign is the
  senior bit, overflow is computed through the XOR of signs (02).
- A register in an instruction is encoded in 5 bits, the values 0…31; the
  register index and the field coincide one to one (02, 2.2).
- The calling convention — the ABI contract, 04-abi.md. The roles are
  listed here; the agreement details live there.

## 1.2. The register file

| Registers | Role |
|---|---|
| R0 | hardware zero (1.2) |
| R1 | the function result |
| R1–R4 | function arguments |
| R5–R15 | callee-saved |
| R16 | the condition register COND (1.4) |
| R17–R20 | temporaries T1–T4 |
| R21–R29 | general temporaries (caller-saved) |
| R30 | the frame pointer FP |
| R31 | the stack pointer SP |

**R0 — the hardware zero.** Reading always yields 0; writing is ignored —
the value does not change, no error is raised. Idioms: absolute addressing
`LOAD Rd, R0, Rs` — memory[Rs]; producing the constant 0: `ADD Rd, R0,
R0`; an empty operand where a field must contain something. R0 is a
full-fledged source in any instruction and a useless destination: it is
not a "protected register" but a fixed value.

**The temp set.** The set temp_regs does not include R16 (COND), R30 (FP)
— a mandatory requirement of the spec. R31 (SP) is added to them: the
requirement names only R16 and R30, but SP is a pointer to a live stack,
and an accidental write of garbage into R31 is a corrupted stack with an
error at a bound far from the site of the mistake — the same rationale as
for R30. The result: temp_regs — R17–R29 [TBD — the divergence from the
ABI list "temporaries R16–R29" is resolved in favor of the explicit
requirement; the rationale in 1.4].

The protection of R16/R30/R31 from accidental use is the compiler's
discipline, not hardware's: these registers must be writable (the prologue
changes R30 and R31; CMP rewrites COND). A role cannot be "locked" — it
can only be left unoccupied.

## 1.3. Arguments and the result

Arguments — R1–R4: four registers. More than four — through the stack
(04).

The result — R1. R1's role is doubled: the result register is at the same
time the first argument register. For the callee, R1 is the place of the
result; until the result is written, it is a legitimate argument No. 1.
No conflict: the result is written after the arguments are read
[TBD — to be fixed in 04].

Returning a pair does not go through R1/R2: R2 is the second argument
(04); how paired returns are arranged — a question of 04 [TBD].

## 1.4. COND — the condition register

COND is R16. It holds the result of a comparison as a signed word:

- **−1** — the first value is less than the second;
- **0** — they are equal;
- **+1** — the first value is greater.

The note on the encoding. A three-way comparison result in a binary
architecture is naturally encoded as the signed number −1/0/+1 — the same
value is convenient as an addend (SGN semantics) and is directly read by
the branches. The index encoding 0/1/2 — the alternative; rejected: "1"
in it means "less," which contradicts the intuition of signed numbers,
and a negative value written into COND by someone other than CMP would
mislead. The encoding −1/0/+1 keeps all other COND values outside the
comparison's semantics and thus honestly distinguishable from a CMP
result [TBD — the final encoding is aligned with the JOV mechanics in
02].

What writes COND: **CMP** — the sole source of a comparison result.

What reads COND: **JZ, JNZ** (COND = 0 / COND ≠ 0), **JPOS, JNEG**
(COND > 0 / COND < 0).

COND is an ordinary register: MOV/LOAD/STORE address R16 alongside the
rest. Writing an arbitrary value into it is possible — and that is not
magic but a consequence of the register being in the file. The discipline
is in the list: between CMP and the branch, the compiler does not write
R16; hand-written code writing garbage into R16 gets meaningful branching
on its own value — predictable behavior (0.5). Transparency is achieved
by the completeness of the list: everything COND can do is listed above —
and nothing more.

**Carry — through COND:** there is no C flag, and arithmetic does not fill
COND — carry is detected programmatically, if needed (the mechanics — 02,
2.4). **Overflow:** there is no V flag; overflow is computed through the
XOR of the operands' signs — programmatically, without a status register
(02).

**JOV** (jump on overflow) is declared in the extended set but has no
source of data: no V flag, and no COND field to write it into. This is a
divergence inside the source spec; the options — dropping JOV or giving
it a defined source — go to 02 [TBD — when 02 is written].

The physical representation of COND — an ordinary word; the logic does
not change when the physics changes (00, 0.8).

## 1.5. Callee-saved and temporaries

- **R5–R15 — callee-saved.** A function using them must save on entry and
  restore on exit. Eleven registers.
- **R17–R20 — temporaries T1–T4.** Demonstrative names; the role is the
  same as R21–R29. Four registers.
- **R21–R29 — general temporaries (caller-saved).** Free inside a
  function; not obliged to survive a call. Nine registers.

The consequence for a compiler: 13 temporaries (R17–R29), 11 callee-saved.
The split is not symmetric — unlike S-T-27 (8 + 8), whose numbers were
chosen for a 27-register file; here the file is 32, and the split 11 + 13
is a fact of the spec, not recalculated for symmetry.

## 1.6. FP and SP

- **R30 — FP, the frame pointer.** Access to the local data and arguments
  of a frame goes by offsets from FP (04).
- **R31 — SP, the stack pointer.** One stack (00, 0.6): PUSH/POP, the
  return addresses of CALL, frames — all in it.

The initial values of both — the memory layout, 03-memory.md; the
direction of growth is downward, a fact of the spec (03).

## 1.7. Width classes and exact ranges

Registers hold words. The sub-word classes — byte (8 bits) and halfword
(16 bits) — exist as language types and for LOADB/STOREB, but do not live
in registers: the word is the unit of register arithmetic [TBD — the
LOADB/STOREB mechanics: sign-extension on load? — resolved in 02].

The exact ranges of the binary carrier:

| Width | Bits | Signed range | Unsigned range | Capacity |
|---|---|---|---|---|
| byte | 8 | −128…+127 | 0…255 | 8 bits |
| halfword | 16 | −32,768…+32,767 | 0…65,535 | 16 bits |
| word | 32 | −2,147,483,648…+2,147,483,647 | 0…4,294,967,295 | 32 bits |

Notes:

- **There are no unsigned operations in the set** — the unsigned column
  is given as the capacity of the representation, not as a class of
  operations; the sign is the senior bit (02) [TBD — whether unsigned
  comparisons remain among the deferred items].
- All numbers are exact, not rounded: a contract does not round
  (CONTRIBUTING).
- There is no extended precision in the architecture; if needed — long
  arithmetic in a library [TBD — as in S-T-27, where the decision is
  fixed explicitly].

**The address.** An address is a 32-bit value; a full address lives in a
register. The instruction format (6+5+5+5+11, 02, 2.4) does not fit a
full address; how JMP and CALL reach a full address — the mechanics of 02
[TBD — the options: a register, a table, an 11-bit offset].

## 1.8. What is not here

- The calling conventions, register preservation across calls — 04-abi.md.
- The memory layout, the initial stack values — 03-memory.md.
- The encoding of registers in instructions — 02-instructions.md, 2.2.
- Flags as registers — not implemented (deferred, 00, 0.5).

## 1.9. Decision registry (brief)

| Decision | Why |
|---|---|
| 32 registers, R0 the hardware zero | A 5-bit field = 32 values; zero is a native idiom (1.2) |
| COND — a register from the file, not a separate one | A fact of the spec: R16 belongs to R0…R31; the difference from S-T-27's PSR is a family one, both natures named (1.1, 1.4) |
| The COND encoding −1/0/+1 | A signed number is honestly distinguishable from "garbage"; the index encoding contradicts the sign intuition (1.4) [TBD] |
| CMP — the sole source of a comparison result | The list of readers — JZ, JNZ, JPOS, JNEG; everything else is outside the semantics (1.4) |
| temp_regs without R16, R30, R31 | The spec's requirement + SP as a live pointer; the protection is compiler discipline (1.2) |
| The temp set R17–R29, not R16–R29 | The divergence "temporaries R16–R29" against "R16 not in temp_regs" is resolved in favor of the explicit requirement (1.2) |
| The split 11 callee-saved + 13 temporaries | A fact of the spec; a 32-register file is not recalculated for symmetry (1.5) |
| The word — the unit of register arithmetic | LOADB/STOREB are memory access, not register access (1.7) [TBD] |
| The full address — in a register | The format 6+5+5+5+11 does not fit a 32-bit address (1.7) [TBD] |
