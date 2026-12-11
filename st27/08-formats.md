# 08. File formats of the Sierp-T family

Status: level 1–2 (contract).
Scope: the file formats of the Sierp-T family — TOBJ, TEXE, TBIN — and the
encoding of trits in files. The formats of the Sierp family (SOBJ, SEXE,
SBIN) are a separate section of the S-32 repository; the symbol and
relocation table forms are shared (8.6, 8.7).
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 8.1. Scope and principles

- **One trit is one byte.** Economy of the file size is not a goal;
  convenience comes first. A tryte (6 trits) occupies 6 bytes, a nyte
  (9 trits) — 9 bytes, a word (27 trits) — 27 bytes, word2 — 54 bytes.
  Composite types occupy the byte count equal to the total number of
  trits: nyte+tryte = 15 trits = 15 bytes, word2+tryte = 60 trits =
  60 bytes. No packing of trits into bytes.
- **Big-Endian everywhere.** Trits go from senior to junior, the senior
  trit first. Multi-byte integer fields (the 4-byte header fields) are
  Big-Endian as well.
- **The prefix rule.** The magic carries the first letter of the language:
  `S` for Sierp files, `T` for Sierp-T files. TOBJ, TEXE, TBIN are Sierp-T
  files; SOBJ, SEXE, SBIN are Sierp files.
- **The magic identifies the format, not the architecture.** As in ELF and
  PE, where one magic covers all architectures and a header field states
  which one the image is for, the magic of this section names the format
  and the language family; it does not distinguish S-T-27 from future
  sibling ternary architectures (S-T-9, S-T-81). Distinguishing images of
  different ternary architectures goes through a header field; the exact
  placement (an extension or a reuse of the current 36-byte header) is
  decided when the second ternary architecture exists [DEFERRED]. Until
  then, the environment discipline holds: images of different
  architectures are never handed to the same loader.
- **Addresses are trit sequences.** In memory and in tables, an address may
  be of any width from one trit to the word (the flexible address form).
  In the tables of this section, the width is fixed per record — see 8.6
  and 8.7.

## 8.2. Encoding of a trit in a byte

One trit occupies one byte. The byte codes of the trit values −1, 0, +1
are not fixed by the external source documents; the proposed coding
[TBD — to be aligned with the VM; one canonical table]:

| Trit | Byte |
|---|---|
| 0 | 0x00 |
| +1 | 0x01 |
| −1 | 0xFF |

Rationale: the byte, read as a signed 8-bit integer, *is* the trit value —
an implementation reads the value without a translation table. Any other
coding (0x02 for −1, ASCII '+', '−', '0') is equivalent as long as it is
fixed here once; "the current version" is not an acceptable phrasing.

## 8.3. TBIN — the flat image

A flat image without a header. The entry point is always 0: execution
starts at offset 0 of the image. The image contains code only [TBD —
whether a data section is admissible in TBIN, and how it is addressed if
so]. TBIN is the load format for environments that know the layout in
advance (a monitor, a boot ROM, a VM starter).

## 8.4. TOBJ — the object file

Magic `TOBJ`. Header — 36 bytes. The external source fixes the size; the
field layout is the proposal below [TBD — to be aligned with the VM]:

| Field | Size | Meaning |
|---|---|---|
| magic | 4 | `TOBJ` |
| version | 4 | format version |
| code_size | 4 | code section, bytes |
| data_size | 4 | data section, bytes |
| code_offset | 4 | offset of the code section |
| data_offset | 4 | offset of the data section |
| sym_offset | 4 | offset of the symbol table |
| sym_count | 4 | number of symbol records |
| rel_offset | 4 | offset of the relocation table |

The number of relocation records is derived: (file size − rel_offset)
divided by the record size of 8.7. Sections follow the header in the order
of their offsets; no gaps are required between them.

The code section is a sequence of instructions in the encoding of 02 —
one trit per byte, no packing. The data section is trit sequences of the
declared types.

## 8.5. TEXE — the executable file

Magic `TEXE`. Header — 36 bytes, with `bss_size` and `flags`. The field
layout — the proposal below [TBD — to be aligned with the VM]:

| Field | Size | Meaning |
|---|---|---|
| magic | 4 | `TEXE` |
| version | 4 | format version |
| entry | 4 | entry point |
| code_size | 4 | code section, bytes |
| data_size | 4 | data section, bytes |
| bss_size | 4 | zero-initialized data, bytes |
| flags | 4 | format flags |
| code_offset | 4 | offset of the code section |
| data_offset | 4 | offset of the data section |

An executable carries no symbol table and no relocation table: relocations
have been applied by the linker. The `bss` section is not stored — it is
allocated and zeroed by the loader; its size is in the header.

The semantics of `flags` are not fixed [TBD]: the proposed minimum is one
bit "the image is position-dependent" (absolute addresses are bound to the
load address). No other bits are defined; undefined flag bits must be zero
on write and must be rejected or ignored — per the loader's documented
choice — on read.

## 8.6. The symbol table

One form for SOBJ and TOBJ. A record is: (name, address, type).

- **name** — a byte string [TBD — the proposed form: one length byte, then
  the bytes of the name; no terminator, no alignment].
- **address** — [TBD — the proposed form: always a full word, 27 trits =
  27 bytes, for uniformity with S-32 regardless of the flexible address
  form; narrower addresses live in instructions and data, not in the
  symbol table].
- **type** — [TBD — the proposed minimum: code, data, absolute].

The table is ordered by symbol index; indexes are 0-based and are the
currency of the relocation table.

## 8.7. The relocation table

Records: (address, symbol index, relocation type).

- **address** — the location to patch, as a byte offset within the code or
  data section [TBD — the proposed form: a 4-byte offset plus the section
  selector, rather than an absolute file offset; the selector distinguishes
  code from data].
- **symbol index** — 4 bytes.
- **relocation type** — [TBD — the proposed minimum:
  R_ABS_WORD — patch a full 27-trit absolute address;
  R_ADDR_N — patch an N-trit address into an in-instruction field, N
  carried in the type value].

The relocation type is what keeps the flexible address form honest at link
time: the linker must know how wide the field being patched is — an
in-instruction address (≤ 24 trits, or ≤ 21 with a prefix) cannot receive
a full word, and writing it anyway would be silent corruption. A
relocation whose value does not fit its type is a link-time error, not a
warning.

## 8.8. Linking rules

Simple by design:

1. Concatenate the code sections of the inputs; concatenate the data
   sections; sum the symbol offsets.
2. For every relocation, resolve the symbol's final address and patch the
   field per its relocation type.
3. A symbol referenced by two inputs and defined by none — an error.
   A symbol defined twice with the same type — an error. No implicit
   resolution order, no "common symbols".

No dynamic linking, no shared libraries, no lazy binding — [DEFERRED],
revisited when a reason appears, not before.

## 8.9. What is not here

- The formats of the Sierp family (SOBJ, SEXE, SBIN) — the S-32
  repository; the symbol and relocation forms are shared with it by the
  rule of 8.6–8.7.
- The trit encoding inside a running VM — 06-vm.md; this section fixes
  files only.
- tekum values in files — they are trit sequences per 07 and occupy bytes
  per 8.1; no special format branch is introduced for them.

## 8.10. Decision registry (brief)

| Decision | Why |
|---|---|
| One trit is one byte | Convenience over economy; no packing to maintain (8.1) |
| Big-Endian for trits and header fields | The family principle, applied to files without exceptions (8.1) |
| The prefix rule S/T | One glance at the magic tells the language family (8.1) |
| TEXE without symbol and relocation tables | Relocations are applied by the linker; an executable is self-sufficient (8.5) |
| Relocation types carry the address width | The flexible address form requires the linker to know the width; silent truncation is forbidden (8.7) |
| A non-fitting relocation is an error, not a warning | Silent corruption contradicts transparency (8.7) |
| Linking is concatenation and patching | Simplicity of the first implementation; complexity is added only with a reason (8.8) |
