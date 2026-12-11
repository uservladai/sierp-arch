# 00. The S-32 framework (the Sierp family)

Status: level 0 (principles, bounds, statuses).
Scope: the principles of the Sierp family, the standing of S-32, the
repository's makeup, the discipline of amendments, what is documented
and what is not.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 0.1. The place of S-32 in the family

- The Sierp family — RISC-like architectures for the languages
  Sierp/Sierp-T. Two are being developed now: S-32 (binary, a 32-bit
  word) and S-T-27 (balanced ternary, a 27-trit word).
- The standing is equal: S-32 is neither the family's chief nor its
  subordinate architecture; each has its own niche. Transferring
  decisions between architectures goes by merit, not by analogy: S-32
  has its own nature (two's complement, the flag question, one stack),
  and its decisions are derived from that nature.
- The planned architectures of the family — [DEFERRED]
  (complexity/priority): S-8, S-64, S-128, S-256 (binary); S-T-9, S-T-81
  (ternary); S-Q-4, S-Q-16 (quaternary); S-D-10, S-D-100, S-D-1000
  (decimal).

## 0.2. The principles of the family

- **The RISC approach.** Simple instructions, a fixed format, a register
  model, load/store separate from arithmetic.
- **Big-Endian.** The byte order — from the senior to the junior.
- **Transparency.** What an instruction does, it does. No hidden actions,
  no hidden conversions (0.4).
- **Separation from the language.** The language declares a construct —
  the architecture supports it or not. The language knows nothing of
  concrete architectures; an architecture knows nothing of a concrete
  language.
- **Separation from compilers.** An architecture describes registers,
  instructions, formats, the ABI. How the compiler generates code is the
  compiler's business. Architectures and languages know nothing of
  compilers; a compiler knows the current versions of its languages and
  target architectures.
- **Separation from the implementation.** The S-32 VM is an
  implementation of the S-32 architecture, not a part of it. The
  architecture describes what the implementation must do; how — the
  implementation's business.

## 0.3. The word and exact ranges

The word is 32 bits; the carrier is two's complement. The sign is the
senior bit; there are no unsigned operations in the set — the word is
exactly int32, with no claims to "long" classes.

- a signed word: −2,147,483,648…+2,147,483,647;
- the unsigned representation (for reference): 0…4,294,967,295.

**The address.** An address is a 32-bit value; the capacity is 2^32
values. A full address always fits in a register R0…R31; it cannot fit
in an instruction — the format is fixed: 6 opcode bits + 3 register
fields of 5 bits + 11 extension bits (02, 2.4), and there is no room for
a full address. The full address is reached through a register or a
table — the same conclusion S-T-27 draws from its instruction limit
(S-T-27, 06, 6.3). A note on the source: the wording of § 1.3, "on the
S-32 architecture the address in an instruction is 32 bits," is
incompatible with the fixed format; the consistent reading — the address
as a value is 32 bits, and an instruction holds only shortened forms
[TBD — the addressing mechanics of JMP/CALL are resolved in 02].

## 0.4. Transparency

- What an instruction does, it does: the list of effects of each
  instruction is the contract; there are no hidden actions.
- Transparency is achieved by the completeness of the list, not by the
  addressability of service states. COND (R16) is an ordinary register of
  the file; its semantics are written into the list (01) [TBD — the
  source's semantics of COND are incomplete: what writes it, what reads
  it].
- Readability over machinery: diagnostics, dumps, the disassembler —
  in a human-readable form.

## 0.5. No undefined behavior

- Every situation in which behavior would be undefined must be defined
  by the contract.
- Arithmetic overflow is not an error but a detectable event: JOV jumps
  on overflow, and overflow is computed through the XOR of signs (a fact
  of the spec, 02). This differs from S-T-27 (there, overflow → R) — a
  consequence of the carriers' difference: in two's complement overflow
  is detectable; in balanced ternary it is the edge of the range.
- A proposal: the single channel of runtime errors is **E**: the program
  stops, the implementation prints a diagnostic [TBD — proposal; the
  memory bounds and other boundary events — the list in 03]. Silent
  continuation with corrupted data is forbidden.
- The heap is a special case: in the source, heap overflow is delivered
  as a signal from __str_concat (syscall 14, 05) — the check lives in
  the string library [TBD — the level of the check: the library or the
  VM].

## 0.6. One stack

- S-32 has one stack: SP (R31), growing down from stack_base. PUSH/POP,
  return addresses, frames — all in it. FP (R30) is initialized to the
  same value as SP.
- The arithmetic stack of S-T-27 (two stacks growing toward each other)
  is a family difference, not an error: the agreements are an
  orientation, not dogma. The two-stack model is not introduced into
  S-32; the question returns if a reason appears [DEFERRED].

## 0.7. Service instructions of the VM

- ADDR, EQ, NE, LT, GT, LE, GE, SYSCALL, PRINT, PRINT_STR — service
  instructions of the S-32 VM. They are not in the architectural set:
  some are emulations (EQ through SUB + JZ), some are built-ins
  (SYSCALL, PRINT).
- The mark "service" is mandatory in every list and listing: mixing the
  service and the architectural is a source of confusion.
- In S-T-27 the service layer lives differently — syscalls from the
  reserved region (S-T-27, 05). Two mechanisms of one idea; the
  alignment of the family difference's style — when writing 05 and 06
  [TBD].

## 0.8. Physics and logic

- The physical representation of state (the VM's memory, the encoding of
  COND, the storage of flags, when they appear) is the implementation's
  business; the contract is behavior. The physics changes — the contract
  does not.
- The file formats (08) are the contract; the VM's internal physics —
  not.

## 0.9. The repository's documents and the discipline of amendments

- The makeup: 00 (this document), 01-registers, 02-instructions,
  03-memory, 04-abi, 05-syscalls, 06-vm, 07-deferreds [TBD — a proposal:
  the flags Z/C, the network syscalls 20–28, and other deferred items;
  the alternative — no 07 at all, since a binary S-32 has no tekum by
  definition], 08-formats; CONTRIBUTING.md; docs/open-questions.md.
- The working specification ("Архитектуры Sierp/Sierp-T") is the source;
  the repository fixes it as a contract. The spec is the source of
  truth: implementations are written under the contract and must conform
  to it; the mark "aligned with the VM" is not used — there are no
  implementations; an implementation is checked against the contract.
- Amendments — only per CONTRIBUTING: an issue, discussion, an entry in
  the section's decision registry, a version, a tag.

## 0.10. What is not here

- The languages Sierp/Sierp-T — the separate document "Языки
  Sierp/Sierp-T".
- Compilers and their diagnostics — their own repositories.
- Implementations as a contract: the VM is described in 06 as
  obligations; the physics is its own business.

## 0.11. Decision registry (brief)

| Decision | Why |
|---|---|
| One stack in S-32 | A fact of the spec; the two-stack model is a family difference, not copied (0.6) |
| Overflow — not an error, a detectable event | JOV and the XOR of signs are facts of the spec; in S-T-27 overflow → R — another decision of another nature (0.5) |
| Service instructions are not architectural | The mark is mandatory; mixing is inadmissible (0.7) |
| The full address — through a register/table | The instruction format does not fit a 32-bit address; the divergence from the source's § 1.3 is marked (0.3) [TBD] |
