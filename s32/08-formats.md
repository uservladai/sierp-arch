# 08. The file formats of S-32

Status: level 1–2 (contract).
Scope: the object, executable and flat formats, the data encoding, the
symbol and relocation tables, the linking rules.
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 8.1. General

- Three formats: **SOBJ** — object, **SEXE** — executable, **SBIN** — a
  flat image without a header. The magic by the first letters: S for
  Sierp (a fact of the spec; mirrored by T for Sierp-T).
- Every multi-byte field of the headers is Big-Endian, the senior byte
  first (00, 0.2). The file's sections run consecutively, without
  alignment padding [TBD — padding: none; the file is read
  sequentially].
- The code section in a file is not the data address space: on load the
  VM places it into the separate code space (06, 3.3); the addresses of
  `entry` and of the symbols are code-space addresses, not data-memory
  ones.
- **version** — 4 bytes; it must match the architecture's SPEC_VERSION +
  the format's version (00, 6.1). The phrasing "the current version" is
  inadmissible: a file carries an exact version.

## 8.2. SOBJ — the object file

The header is a fact of the spec, 28 bytes:

| Offset | Field | Size | Meaning |
|---|---|---|---|
| 0 | magic | 4 | `SOBJ` |
| 4 | version | 4 | SPEC_VERSION + the format's version |
| 8 | entry | 4 | the entry point; in an object file — 0 [TBD] |
| 12 | code_size | 4 | the code section's size in bytes |
| 16 | data_size | 4 | the data section's size in bytes |
| 20 | sym_offset | 4 | the symbol table's offset from the file's start |
| 24 | reloc_offset | 4 | the relocation table's offset from the file's start |

The divergence from the source is named: six fields are listed (24
bytes) against the declared 28, and the relocation table, mentioned in
the text, had no offset field of its own. The decision: `reloc_offset`
is added — the sum reaches 28, and the relocations gain an address in
the file [TBD — the divergence is named; the alternative — read the
header as 24 bytes and locate the relocations from sym_offset + the
table's size — rejected: it demands knowing the symbol's size while
parsing].

After the header: code, data, the symbol table, the relocation table —
in ascending offsets [TBD — the sections' order: by offsets; the sizes
of code/data are known from the header].

## 8.3. SEXE — the executable file

The header is a fact of the spec, 28 bytes (seven fields — it adds up
without amendments):

| Offset | Field | Size | Meaning |
|---|---|---|---|
| 0 | magic | 4 | `SEXE` |
| 4 | version | 4 | SPEC_VERSION + the format's version |
| 8 | entry | 4 | the entry's address in the code space |
| 12 | code_size | 4 | the code section's size |
| 16 | data_size | 4 | the data section's size |
| 20 | code_offset | 4 | the code section's offset from the file's start |
| 24 | data_offset | 4 | the data section's offset from the file's start |

After the header: code, data — at their offsets. SEXE holds no
relocations: the executable image is already linked, every absolute
address resolved.

## 8.4. SBIN — the flat image

- No header; the contents — executable code as is.
- **The entry point is always 0** — a fact of the spec.
- The purpose — minimal images and loading at a fixed address; no data
  appears on load — the data section is empty [TBD — should a program
  need data, SBIN does not fit; a consequence of the format, not a
  defect].

## 8.5. The symbol table

- The purpose — one shared form for SOBJ (and for S-T-27's TOBJ — "one
  shared form" is a fact of the spec, Part V).
- A record is a fact of the spec: (name, address, type). The proposed
  layout:

| Field | Size | Meaning |
|---|---|---|
| name_len | 1 | the name's length in bytes, 0…255 |
| name | name_len | the name, no terminator |
| address | 4 | the address in the code space |
| type | 1 | the symbol's type [TBD — the type codes: 0 = a function, 1 = data; a minimum] |

- The proposal mirrors S-T-27 (S-T-27, 08, 8.6): a length byte without a
  terminator; the fixed address width — the full word [TBD — a
  confirmation].
- The records run consecutively without alignment; the record count
  follows from sym_offset and reloc_offset [TBD — the alternative: a
  sym_count field in the header; rejected — the header is fixed by the
  spec].

## 8.6. The relocation table

- A record is a fact of the spec: (an address, a symbol's index, the
  relocation type). The proposed layout:

| Field | Size | Meaning |
|---|---|---|
| address | 4 | the address of the field to be patched (in the code section) |
| symbol_index | 4 | the index into the symbol table |
| reloc_type | 1 | the relocation type |

- The relocation types — the minimal set [TBD — a proposal]:

| Type | Meaning |
|---|---|
| R_ABS | the symbol's absolute 32-bit address (for JMPR/CALLR and data) |
| R_REL11 | a jump offset: the value = the symbol's address − the instruction's address, with a range check −1024…+1023 |

- R_REL11 exists because the direct JMP/JZ/JNZ/CALL in S-32 are relative
  (02, 2.7): on linking the offset must be computed and range-checked.
  Out of range — a linker error [TBD — the linker's error codes lie
  outside the architectural contract].
- Relocation records point into the code section; data relocations go
  through R_ABS [TBD].

## 8.7. The linking rules

- A plain concatenation of the code sections: the second object's code
  section is appended to the first; the symbols' offsets are summed
  (a fact of the spec).
- Absolute addresses (R_ABS) are updated to the symbol's final address;
  relative ones (R_REL11) — computed and range-checked.
- The data: the data sections concatenate; data addressing goes through
  absolute addresses in registers (01, 1.7) [TBD — binding the data to
  the load address: S-T-27's TEXE has a flags bit for this; here SEXE
  carries no flags — the question below].
- Duplicate symbols — a linker error; unresolved symbols — likewise
  [TBD — the linker's error mechanics lie outside the architectural
  contract].

## 8.8. The data encoding

- The trit encoding (Part V, 5.3 of the source) does not apply to S-32:
  the carrier is binary, the byte unit is native [TBD — the source's
  section 5.3 reads as the Sierp-T norm; for Sierp the place is empty].
- Words in the data section — Big-Endian (02, 2.5): the senior byte at
  the junior address. Byte values — as is.
- The sizes agree: a word = 4 bytes — identical to the file's bytes; no
  packing or economy (convenience over economy, a fact of Part V).

## 8.9. What is not here

- The Sierp-T formats (TOBJ, TEXE, TBIN) — S-T-27, 08.
- A debug-information format — [DEFERRED].
- The linker's error codes — outside the architectural contract (8.7).
- The VM's internal memory physics — 06, 6.2.

## 8.10. Decision registry (brief)

| Decision | Why |
|---|---|
| The headers of 28 bytes, Big-Endian | Facts of the spec (8.2, 8.3) |
| SOBJ + reloc_offset | The sum reaches 28; the relocations gain a file address; the divergence is named (8.2) [TBD] |
| entry = 0 in SOBJ | An object file is not executed; the value is a place, not semantics (8.2) [TBD] |
| A symbol: name_len + a name without a terminator + a word + a type | "One shared form" with TOBJ; mirrors S-T-27 (8.5) [TBD] |
| Relocations: R_ABS + R_REL11 | The minimal set; R_REL11 follows from relative jumps (8.6) [TBD] |
| Linking — concatenation and summing | A fact of the spec (8.7) |
| No trit encoding | The carrier is binary; the source's 5.3 is the Sierp-T norm (8.8) |
