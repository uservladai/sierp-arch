# 00. Principles of the S-T-27 architecture

Status: level 1–2 (contract).
Scope: the S-T-27 architecture — the ternary contract between a compiler
and an execution (hardware or a virtual machine).
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 0.1. What S-T-27 is

S-T-27 is a ternary balanced RISC-like architecture of the Sierp family,
the target architecture of the Sierp-T language. Balanced ternary arithmetic,
word = 27 trits, a PSR instead of flags, three-way control transfer, two
stacks, a prefix mechanism for extending the instruction set.

Positioning: S-32 and S-T-27 are equal-standing architectures for different
number systems. Neither is primary nor secondary; each has its own niche.
Planned sibling ternary architectures — S-T-9, S-T-81 — are deferred
(complexity/priority).

This document answers the question of *why* the architecture is built this
way and not otherwise. The specifics live elsewhere: registers (01),
instructions (02), memory (03), ABI (04), syscalls (05), the VM (06),
tekum (07). Here — the principles from which the specifics follow.

## 0.2. Balanced ternary — first-class arithmetic

A trit takes values −1, 0, +1. This is not "a bit with a third state" and
not an emulation: all arithmetic of S-T-27 is built on the balanced ternary
representation, from addition to comparison.

Consequences the architecture must preserve:

- **The sign is built into the number.** There is no separate sign digit.
  Negation is trit inversion (TINV). The inversion of zero yields zero:
  −0.0 does not exist.
- **The range is symmetric.** A carrier of N trits covers ±(3^N − 1)/2 —
  without the "one extra negative" asymmetry of two's complement. For word
  (N = 27) this is ±3,812,798,742,493.
- **Comparison against zero is a native operation.** The sign of a number
  is its senior non-zero trit; three-way branching by sign is not an add-on
  but a direct read of the representation.

Note. Carry in the addition of multi-digit numbers exists in balanced ternary
as in any positional system with a bounded digit set: 1 + 1 = 2 = −1 with a
carry of +1. The difference from binary lies elsewhere: there is no sign
digit and no two's-complement range asymmetry, so "overflow" does not arise
here as a separate flag mechanism. Precision extension goes through word2
and word3, not through a carry flag (see 01).

## 0.3. Units and width

- **Trit** — the minimal unit of state: three values.
- **Tryte** — 6 trits; **nyte** — 9 trits.
- **word = 27 trits = 3 nytes.** The word is a whole number of nytes but not
  of trytes (27 = 4.5 trytes), so tryte-aligned packing of a word is not
  integral. The file format does not pack by trytes either: one trit is one
  byte, convenience over economy.
- **Capacity of a word: 27 × log2(3) ≈ 42.8 bits.** The range ±3,812,798,742,493
  is wider than int32 (±2,147,483,647) and narrower than a 64-bit long: the
  middle class, without claiming to be "64-bit".
- **word2 = 54 trits, word3 = 81 trits** — double and triple width classes
  for extended arithmetic. Exact ranges — in 01-registers.md.

The width 27 is not "the closest to 32". It is an independent decision of
the ternary world, and it owes nothing to the familiar binary gradations.

## 0.4. The family principles as applied to S-T-27

The six family principles hold here:

- **The RISC approach.** Simple instructions, a variable format (9/12/15
  trits), a register model, load/store separated from arithmetic.
- **Big-Endian.** Trits from senior to junior; Big-Endian when written
  to a file.
- **Transparency.** What an instruction does is what it does. No hidden
  actions, no undocumented modes, no "smart" optimizations that change
  observable behavior.
- **Independence from the language.** The language declares a construct —
  the architecture supports it or not. The architecture knows nothing about
  any particular language.
- **Independence from compilers.** The architecture describes registers,
  instructions, formats, the ABI. How a compiler generates code is the
  compiler's business.
- **Independence from the implementation.** The S-T-27 VM is an
  implementation of the architecture. How the implementation executes
  instructions is the implementation's business.

A consequence of transparency at the architecture level: it embeds no checks
that were not requested. No hardware bounds-checking, no automatic memory
clearing. "Trust" is a principle of the language; in the architecture it
comes down to exactly one thing — the absence of unrequested magic.

## 0.5. No undefined behavior at the ISA level (a goal)

Linguistic undefinedness and architectural undefinedness are different
things. The second is inadmissible: **every instruction is defined for every
admissible input** — the result may be saturation, a runtime error (R), or a
predetermined value, but never "anything".

From this, the language semantics gain a footing: "behavior is determined
by the target architecture" is a guarantee, not a loophole. Undefinedness
stays where it belongs — at the boundary of "the programmer did not say
what they want" — and never inside the machine.

[DEFERRED] The memory layout of S-T-27 is not yet fixed (03-memory.md),
and so the behavior of LOAD/STORE beyond the memory bounds is not fixed
either. Until the mark is resolved, the proposed value is R (a runtime
error), not garbage; the decision is fixed in 03-memory.md and 06-vm.md.

## 0.6. Three-way control transfer as the native form

A trit is the natural value of a condition: −1, 0, +1. A comparison yields
exactly one of three values, and the control transfer is direct: CMP fills
the PSR, JZ/JPOS/JNEG read it. Binary "if/else" on a ternary machine is the
degenerate special case, not the other way around.

Additionally (via the prefix mechanism, not for the MVP): BLT/BEQ/BGT —
a direct comparison of two registers without filling the PSR; JMPB — a
jump through a branch table for match. Both mechanisms coexist with
CMP + PSR.

The semantics of landing in an arm (including edge values of tekum) —
the language's business and section 07; the architecture provides
comparison and branch instructions shaped for the sign. Encoding details —
02-instructions.md.

## 0.7. Two stacks

S-T-27 carries two stacks: an **arithmetic** one and a **system** one.
A solution of Forth lineage: the data flow and the call flow are separated.

- The arithmetic stack — the working area of computation; PUSH/POP
  address it.
- The system stack — return addresses.

The point of the separation: arithmetic cannot corrupt a call frame, and
calls do not depend on computation depth. The stack pointers are R23
(arithmetic) and R24 (system). Layout details — 03-memory.md and 04-abi.md.

## 0.8. Status and memory

**PSR — the Processor Status Register.** There are no flags. A comparison
yields exactly one of the three values −/0/+; holding three mutually
exclusive flags for one value is redundant. The PSR is a separate register,
not one of the 27 general-purpose ones. Its physical representation (how
−/0/+ is stored: two bits, a byte, a packing) is the implementation's
business; the logic does not change when the physics changes.

**Memory.** An address may be any width from one trit to the word (27 trits)
inclusive, including composite (addr3+addr6 = 9, addr9+addr9 = 18, and so
on) — the flexible address form. In an instruction, stricter limits apply:
without a prefix, an in-instruction address is at most 24 trits; with a
prefix, at most 21. A full 27-trit address does not fit into an instruction
in any format; it is reached indirectly — through a register (JMP Rn) or a
memory table (JMPB). The memory layout of S-T-27 is not yet fixed —
the gap is closed in 03-memory.md: segments, initial stack pointers, the
string heap [TBD].

## 0.9. Floating point

The float format of S-T-27 is tekum; everything decided about it is fixed
in section 07 (`07-tekum.md`). This document neither defines it nor
restates it.

## 0.10. Relation to the binary world

S-T-27 does not emulate binary-ness. Conversion of values between the
ternary and binary kinds is explicit only, through integers only; there are
no silent "compatible" representations. This is a price and a gain at once:
losing compatibility with the binary software world, in exchange for the
absence of an entire layer of hidden conversions and double roundings.

## 0.11. What the architecture does not do

- **No backwards compatibility.** The architecture is young; versions
  before 1.0 may break. Compatibility is not a goal (the same stance as
  the language's).
- **No binary emulation mode.** Binary code does not run on S-T-27;
  porting means recompilation from source.
- **No hardware magic in place of trust.** Everything the language left
  to the programmer, the architecture leaves to the programmer too.
- **No undocumented instructions.** All 27 base opcodes are occupied;
  extension goes only through the prefix mechanism, with HALT as the first
  prefix (it vacates its opcode for the prefix). The encoding space is
  either specified or explicitly reserved: no accidental "occupied" values.

## 0.12. Decision registry (brief)

Full text — `docs/decision-registry.md`.

| Decision | Why |
|---|---|
| Balanced ternary, not unsigned ternary | Range symmetry, the sign in the representation, native comparison by sign (0.2) |
| word = 27 trits = 3 nytes | The middle class between int and long; an independent ternary gradation (0.3) |
| PSR instead of three flags | A comparison yields exactly one of three values; three mutually exclusive flags are redundant (0.8) |
| Three-way branching | A trit condition is a native value, not an emulation (0.6) |
| Two stacks | Separation of the data flow and the call flow, as in Forth (0.7) |
| Prefix mechanism for extension | All 27 opcodes are occupied; HALT is the first prefix (0.11) |
| DIV → the pair Rd, Rd+1 | All 27 registers are allocated; there is no spare register to spend on a remainder (02) |
| LOADI −13…+13 | Three trits of immediate value; larger values — via Horner's scheme (02) |
| Explicit conversions through integers | No silent conversions between kinds (0.10) |
