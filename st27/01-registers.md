# 01. Registers of S-T-27

Status: level 1–2 (contract).
Scope: the register file, register roles, the PSR, B, the width classes
with their exact ranges.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 1.1. General

- **27 general-purpose registers R0…R26.** Each holds one word — 27 trits.
  There are no separate registers of other widths.
- **PSR** — the status register: one ternary value −/0/+ (1.8).
- **B** — the branch table pointer (1.9).
- The PSR and B are not among the 27 general-purpose ones: all 27 are
  allocated (1.2). Neither is addressable by the general instructions —
  1.8 and 1.9 explain why.
- A register in an instruction is encoded in 3 trits, the values 0…26; the
  register index and the field coincide one to one (02, 2.2).
- The calling convention (which registers are called what) is the ABI
  contract, 04-abi.md. The roles are listed here; the agreement details
  live there.

## 1.2. The register file

| Registers | Role |
|---|---|
| R0 | hardware zero (1.3) |
| R1 | the function result |
| R1–R6 | function arguments |
| R7–R14 | callee-saved |
| R15–R22 | temporaries (caller-saved) |
| R23 | the arithmetic stack pointer |
| R24 | the system stack pointer |
| R25 | the frame pointer FP |
| R26 | the global pointer GP |

R1's role is doubled: the result register is at the same time the first
argument register. For the callee, R1 is the place of the result; until
the result is written, it is a legitimate argument No. 1. No conflict:
the result is written after the arguments are read [TBD — to be fixed
in 04].

## 1.3. R0 — the hardware zero

Reading R0 always yields 0. Writing R0 is ignored — the value does not
change, no error is raised.

Idioms of R0:

- absolute addressing: `LOAD Rd, R0, Rb` — memory[Rb] (02, 2.7);
- producing the constant 0: `ADD Rd, R0, R0`;
- an empty operand in instructions where a field must contain something.

R0 is a full-fledged source in any instruction and a useless destination.
It is not a "protected register" but a fixed value: transparency demands
that writing R0 be silent and predictable, not an error.

**The temp set.** The definition of the temp set does not include R23,
R24 (the stack pointers), R25 (FP), R26 (GP) — mirroring the S-32
requirement "R16 and R30 are not in temp_regs", with a stronger
motivation here: an accidental PUSH with garbage in R23 is not a "wrong
result" but a corrupted stack whose error surfaces at a bound far from
the site of the mistake. There is no hardware protection of R23–R26 — and
none can be: these registers *must* be writable (functions change R24 in
the prologue and save registers through R24), so the discipline lives in
the compiler, which knows what it writes. The assembler and hand-written
code write R23–R26 freely — the ABI is a contract between functions, not
a hardware-level prohibition. The debugger shows R23/R24 separately in
the dump (06, 6.8): these are the only registers the whole execution
environment rests on.

## 1.4. Arguments and the result

Arguments — R1–R6: six registers (S-32 has four, R1–R4; a larger register
file means more slots; on S-T-27, six). More than six arguments — through
the system stack (04).

The result — R1. Returning a pair (for example, DIV: quotient and
remainder) does not go through R1/R2 — R2 is the second argument (04);
DIV places the pair Rd, Rd+1 at the programmer's choice (02, 2.5).

## 1.5. Callee-saved and temporaries

- **R7–R14 — callee-saved.** A function using them must save on entry and
  restore on exit. Eight registers.
- **R15–R22 — temporaries.** Free for use inside a function; not obliged
  to survive a call. Eight registers.

The split is symmetric: 8 + 8. The consequence for a compiler: on entering
a function with no saves, R15–R22 and R1–R6 (after the arguments are read)
are available — 15 working registers without a single save instruction.

## 1.6. The stack pointers

- **R23 — the arithmetic stack.** The sole operand of PUSH/POP (02, 2.7).
- **R24 — the system stack.** The return address of CALL, the value of RET
  (02, 2.8).

The initial values of both — the memory layout, 03-memory.md. The direction
of growth — proposed downward [TBD, to be fixed in 03].

## 1.7. FP and GP

- **R25 — FP, the frame pointer.** Access to the local data and arguments
  of a frame goes by offsets from FP (04).
- **R26 — GP, the global pointer.** An ordinary general-purpose register:
  no instruction reads it implicitly, the initial value is 0, and the
  loader may overwrite it (loading is part of the environment, 06).

The note on GP. The minimal contract — because the semantics of GP never
manifested in any section: no instruction of S-T-27 needs a base for
global data. The addressing of LOAD/STORE is base+index with R0
(02, 2.7); global data are reachable through any register with a computed
address. GP stays in the file by symmetry with S-32 and as an anchor for
the future: if instructions with a short address relative to GP appear
(the economy of code on global data — a candidate for the prefix set,
02, 2.9), they will have their holder already. "No instruction reads GP
implicitly" follows directly from 0.4: the moment such an instruction
appears, its dependence must enter the list of 02.

R23–R26 are registers with permanent roles, but not hardware-protected:
their contents change through ordinary instructions. The protection is
ABI discipline (04).

## 1.8. The PSR

The PSR holds the result of a comparison — one of three values: −, 0, +.
It is one ternary value, not three flags: the values are mutually
exclusive, and holding three flags for one value is redundant (the
position of 00, 0.8).

Writes to the PSR: **CMP** only (02, 2.8). Reads: **JZ, JNZ, JPOS, JNEG**
(branches), **TSEL** (the three-way select), **JMPB** (the branch table
index — PSR −/0/+ → 0/1/2).

**The PSR is not addressable by the general instructions:** it is not
read by MOV/LOAD and not written by STORE/MOV.

The note. "Reading the PSR by an instruction" means converting one
ternary value into a 27-trit word: a trit −/0/+ becomes −1/0/+1. That is
no longer a move but a conversion — MOV by definition copies without
conversion, and a hidden conversion inside it would be magic, forbidden
by 0.4. Writing is more dangerous than reading: an arbitrary trit in the
PSR makes CMP no longer the sole source of status, and all control — JZ,
JPOS, JNEG, TSEL, JMPB — sits on the PSR; a channel for faking the status
past the comparison appears. The set suffices: "compare — call — branch
on the old comparison" is expressed by a redo of CMP — two instructions
against a save-and-restore mechanism for the status; the situation is
rare, and its honest form is comparing again after the return.

Transparency (00, 0.4) is achieved by the completeness of the list, not
by addressability: everything the PSR can do is listed above — and
nothing more. The physical representation of the PSR (two bits, a byte,
a packing) is the implementation's business; the logic does not change
when the physics changes (00, 0.8). The escape hatch, should a reason
appear, is the prefixed READPSR/READB instructions (02, 2.9): taking
access away is more expensive than not granting it, so now — a
prohibition, later — an extension [DEFERRED].

The initial value of the PSR at program start [TBD — proposal: 0].

## 1.9. B

B is the pointer to the branch table. Write: **SETB Rt**. Read: **JMPB** —
pc = B[PSR]. The table lives in memory; a table entry is an address of
variable width (02, 2.9; 03).

B is not a GPR: it is not addressed by the general instructions,
symmetrically with the PSR. A STORE into B would allow assembling
indirect jumps past SETB — there is no utility in that, and the
uniformity "the PSR and B are not addressed" keeps the contract shorter.

## 1.10. Width classes and exact ranges

Registers hold words. **word2/word3 are not a hardware class:** the
values live in memory and in pairs of adjacent registers; the
extended-precision arithmetic is composition from base instructions via
SUM3 (02, 2.6). Passing word2/word3 as arguments — an adjacent pair, the
rule of the same decision (04, 4.9).

The note. There is no room — and that is not a euphemism: all 27
registers are allocated (1.2). Allocating a pair for 54 trits means
taking a role from existing registers, or introducing "conditional" pairs
existing only in word2 instructions — a second register file disguised as
pair formation. SUM3 was invented exactly for this: adding word2 — the
senior word plus the junior plus the carry, three inputs; multiplication
and division — long arithmetic in a library; the goal of the class is
range coverage, not performance. A precedent inside the architecture: DIV
already places the pair Rd, Rd+1 (02, 2.5) — register pairs as carriers
of extended values already exist in the set. The acknowledged risk: a
compiler for word2/word3 is more complex than "one instruction" —
accepted, because the class is by definition infrequent: it is for the
tasks where the binary world reaches for 128 bits. The path forward: if
word2 arithmetic turns hot, prefixed WADD/WMUL are introduced without
breaking the base set (02, 2.9) [DEFERRED].

The exact ranges of a balanced ternary carrier of N trits are ±(3^N − 1)/2:

| Width | Trits | Range | Capacity |
|---|---|---|---|
| tryte | 6 | ±364 | ≈ 9.5 bits |
| nyte | 9 | ±9,841 | ≈ 14.3 bits |
| word | 27 | ±3,812,798,742,493 | ≈ 42.8 bits |
| word2 | 54 | ±29,074,868,501,520,029,845,195,084 | ≈ 85.6 bits |
| word3 | 81 | ±221,713,244,121,518,884,974,124,815,309,574,946,401 | ≈ 128.4 bits |

Notes to the table:

- **word is wider than int32** (±2,147,483,647) and narrower than long64
  (±9,223,372,036,854,775,807): the middle class, without claiming to be
  "64-bit" (00, 0.3).
- **word2 is wider than long64** by more than three thousand times:
  the extended arithmetic of S-T-27 covers tasks for which the binary
  world reaches for 128 bits.
- **word3 is wider than int128** (±1.7×10^38): the triple width covers all
  of int128 with room to spare — the composition of three words yields
  128.4 bits of capacity.
- All numbers are exact, not rounded: a contract does not round
  (CONTRIBUTING).

**The address.** An address of variable width — from one trit to the word
(00, 0.8); the full address — 27 trits — fits in a register: R0…R26 can
always carry the full address, and JMP Rn covers the whole address space.
The address capacity: 3^27 ≈ 7.6×10^12 values — counted by bytes (one trit
is one byte, 08, 8.1), that is ≈ 7.6 TB of addressable trytes; the real
memory size — the layout of 03 [TBD].

## 1.11. What is not here

- The calling conventions, register preservation across calls — 04-abi.md.
- The memory layout, the initial stack values — 03-memory.md.
- The encoding of registers in instructions — 02-instructions.md, 2.2.

## 1.12. Decision registry (brief)

| Decision | Why |
|---|---|
| 27 registers, R0 the hardware zero | A 3-trit field = 27 values; zero is a native idiom of ternary arithmetic (1.2–1.3) |
| Six arguments (R1–R6) | A larger file than S-32's — more slots; equal standing, not copying (1.4) |
| 8 callee-saved + 8 temporaries | Symmetry; 15 working registers with no saves (1.5) |
| The PSR — one value, not three flags | A comparison yields exactly one of three; three mutually exclusive flags are redundant (1.8) |
| The PSR and B are not addressable by general instructions | MOV with conversion is magic (0.4); STORE into the PSR is a channel of fake status; a redo of CMP suffices (1.8–1.9) |
| The temp set without R23–R26 | The protection of the stacks and FP/GP is compiler discipline; hardware protection is inexpressible (1.3) |
| Registers hold words only | word2/word3 — memory and pairs via SUM3; all 27 registers are allocated (1.10) |
| GP — an ordinary register, no implicit reads | GP's semantics never manifested in any instruction; an anchor for the future (1.7) |
