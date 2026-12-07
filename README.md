# Sierp Architectures (S-32, S-T-27)

Target architecture specifications for the Sierp and Sierp-T languages.

S-32 — a binary architecture (word = 32 bits, int = 32, long = 64).
S-T-27 — a ternary architecture (word = 27 trits, balanced ternary
arithmetic).

An architecture, as understood here, is a contract between a compiler and
an execution (hardware or a virtual machine): registers, instruction set,
ABI, memory layout, OS entry points.

## What this repository is

- The single source of truth for the S-32 and S-T-27 architectures.
- The document compilers reference: a compiler *implements* the
  architecture, it does not define it.

## What this repository is not

- Not the Sierp/Sierp-T language specification — it lives separately
  (see the spec repository). The language does not change when the target
  architecture changes — which is why architectures are not described in it.
- Not an implementation. Compilers, emulators, and debuggers live in the
  tools repositories. This is contract only.

## Principles

- **One architecture — one contract.** A revision of the architecture does
  not bump the language version, and vice versa.
- **The architecture knows nothing about languages.** The instruction set
  is described without mentioning Sierp syntax. Mapping language constructs
  to instructions is the compiler's job.
- **Publication date is priority.** Every revision is dated and tagged.
  A public date fixes precedence — without patents and without registries.

## Versioning

Each architecture is versioned independently:
`arch/s32/SPEC_VERSION.txt` and `arch/st27/SPEC_VERSION.txt`.

SemVer. While at 0.x, breaking changes are possible. Version 1.0 is a
promise of stability; it will be made no earlier than the promise can
be kept.

Tags: `s32/v0.001`, `st27/v0.001` — the architecture prefix is mandatory,
so revisions of different architectures do not get mixed up in one
tag namespace.

## Elaboration levels

As in the language specification, documents develop across levels 1–6
(see docs/meta/spec-levels.md):

- levels 1–2 — the contract: what is guaranteed to the programmer
  and the compiler;
- levels 3–4 — implementation and verification: detailed instruction
  tables, runtime diagnostics, tests;
- levels 5–6 — practice: idioms, the decision registry.

A level is the depth of elaboration of a section, not a "version" of
the architecture.

## Status

The architectures are under active development. The most stable parts —
base types and registers. Compilers implementing these architectures:
see the tools repositories (links added as they are published).

## License

Texts — CC-BY-4.0. The license on the text does not restrict implementing
the architecture: the rules described in the specification are not
protected by copyright.