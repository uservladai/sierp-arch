# 07. tekum — an external format

Status: level 1–2 (contract).
Scope: the S-T-27 architecture. tekum is absent in S-32: the format is
ternary and does not carry over into the binary kind (see 7.2).
Marks: [DEFERRED], [TBD] — revised continuously, resolved as the document
matures.

---

## 7.1. Normative reference

The tekum format is defined by an external standard:

> L. Hunhold. **Tekum: Balanced Ternary Tapered Precision Real Arithmetic.**
> arXiv:2512.10964v1, 2025-11-25. DOI: 10.48550/arXiv.2512.10964.

This document **does not reproduce** the definition of the format: neither
the encoding, nor the tables, nor the rounding formulas. The source has
priority. This document defines only how tekum is embedded into the
S-T-27 architecture and into the Sierp-T language.

If this document and the tekum standard disagree, the standard is correct;
the disagreement is recorded as a defect of this document.

Lineage of the format: tekum is the ternary continuation of takum
(L. Hunhold), which in turn continues posit (J. Gustafson). Knowing the
lineage is needed for reading the standard, not for programming: an
implementation follows the tekum standard only.

## 7.2. What the architecture defines and what it does not

Defined (this document):

- that tekum is the only float format of the ternary kind on S-T-27;
- how tekum values are represented in the trit carriers of S-T-27 (7.4);
- which conversions are allowed at the boundary between tekum and integers
  (7.3);
- which version of the standard is pinned by the architecture (7.5).

Not defined (the tekum standard):

- the encoding of values (regimen and mantissa, exponent, ∞, NaR);
- operation semantics: addition, multiplication, division, comparison —
  per the standard;
- the rule for narrowing: truncation = rounding, per the standard.

The Sierp-T language, in turn, does not redefine tekum semantics: the
language provides the format, the implementation follows the standard.
Priority chain: tekum standard → this document → compiler → VM.

## 7.3. Binding to the Sierp-T language

A summary of language rules relevant to the architecture. The rules are
restated from the Sierp-T language specification; only what a compiler must
reflect on S-T-27 is repeated here.

**Literal.** `0.0tekum`. Without the tekum suffix you do not get a tekum:
the suffix is mandatory, as for posit and takum — per the language
specification.

**Comparison.** Per the language specification: NaR is unordered — any
comparison involving NaR is false, except `!=`, which is true. NaR ≠ NaR.
Everything else — by value. Ordering — per the tekum standard.

**The if condition.** tekum converts to trit by sign: positive → first arm,
negative → second, zero → third. **NaR → runtime error (R)**: the sign of
NaR is undefined, and silently falling into the third arm would conflate
"zero" and "no value" — a decision of the language specification. Idiom:
check `is_nar(x)` before `if`, as the language specification prescribes.
The compiler does not insert the check itself — that is the trust paradigm;
but it has no right to discard it as "dead code" either: R on this path is
language semantics.

**Conversions** — the rules per the language specification:

- tekum ↔ trit..word — via explicit `as` only.
- tekum to the binary kind (f32, f64, posit, takum, decimal, fixed) —
  forbidden. Different number systems, different rounding semantics.
  The detour — through an intermediate integer, consciously and explicitly.
- Narrowing tekum to a narrower tekum is truncation, and truncation equals
  rounding: no carries, no double rounding. This is a property of the
  standard, not an invention of the architecture; the architecture merely
  must not violate it.

**No −0.0.** The sign is built into the encoding; negative zero does not
exist in tekum (as in posit/takum). On S-T-27 this agrees with the target
arithmetic: negating a value is trit inversion (7.4), and the inversion of
zero yields zero.

## 7.4. Representation on the S-T-27 architecture

**Carrier.** A tekum value is a sequence of trits in the standard's
encoding. The format is parametric in width n; admissible n — per the
standard (n ≥ 8). How format widths relate to the widths of language types
(word = 27 trits, etc.) — [DEFERRED]: a decision is needed on whether tekum
of arbitrary width is stored in memory aligned to trytes, or whether a
family of types tekum<N> is introduced. Until this mark is resolved,
implementations should store tekum in memory as a sequence of trits with
no alignment assumptions.

**Negation.** On S-T-27, negation of tekum is trit inversion (TINV), with
no carries. This is not a new rule but a consequence of the standard: the
sign is built into the encoding. The architecture fixes: `neg(tekum)` is
realized without recourse to arithmetic, by the inversion operation;
emulations and hardware implementations must preserve this property,
otherwise bit-level identity with the reference breaks.

**Truncation = rounding.** At the architecture level this means: narrowing
tekum of width n to width m < n is an operation on the senior trits,
requiring no round-to-nearest and producing no carry into the sign.
Operations that modify junior trits after truncation are forbidden: they
would violate the central property of the format.

**Overflow and underflow.** Saturation to ∞ or to zero — per the tekum
standard. The architecture defines no signaling flags: tekum is
deterministic, there are no "quiet" rounding modes as in IEEE 754.

**Registers and ABI.** Passing tekum as a function argument, alignment in
structures, interaction with the S-T-27 register model —
[DEFERRED] until the revision of `04-abi.md`.

**Density.** The advantage of the format on a ternary carrier is
information density: a trit carries log 3 / log 2 ≈ 1.585 bits. The
comparison of the capacity of tekum-n with binary formats of the same
carrier length lives in `docs/comparison.md`. This document asserts no
density claims: density follows from the standard and the width.

## 7.5. Pinning the standard version

The S-T-27 architecture pins **v1** of the standard (arXiv:2512.10964v1).

A caution from posit history: early posit versions contained ∞; later ∞
was removed in favor of a single NaR. A format in preprint state can
change. Therefore:

- a change of the tekum standard version that alters the encoding is a
  **breaking change of the architecture**: a revision of S-T-27 is
  required, with a CHANGELOG entry prefixed `[st27]`;
- a version change that does not alter encoding or semantics (editorial)
  is not breaking, and is recorded in the decision registry;
- compilers and VMs must state which version of the tekum standard they
  are consistent with; "the current version" is not an acceptable phrasing.

## 7.6. Verification: an independent oracle

The tekum implementation in VMs and compilers is verified against an
independent implementation, not against itself.

Oracle: **tritlib** (PyPI) — a tekum implementation on balanced ternary
arithmetic (type `TFloat`, widths ≥ 8, truncation = rounding, ∞ and NaR).

Conformance testing is mandatory at minimum for: arithmetic at the edges
of the range, narrowing between widths, ∞ and NaR across all arithmetic
and comparison operations, sign inversion, and NaR behavior in if (R).
The test suite lives in the tools repository, not here; this document
states the requirement only.

## 7.7. Licenses and attribution

- The format (mathematical rules) is not protected by copyright:
  implementing tekum is free, no permission required.
- The text of Hunhold's paper is protected by its arXiv license — which
  one, check on the paper's page before copying any tables or phrasings.
  This document reproduces nothing from the paper's text.
- Implementing tekum in ternary arithmetic on top of a binary machine
  (emulation in a VM) is free to the same degree: the rules are
  unprotected, the code is written from scratch.

Attribution is given in every document where tekum first appears:
the arch repository README, this document, the decision registry.

## 7.8. Decision registry

Brief entries; full text — `docs/decision-registry.md`.

| Decision | Why |
|---|---|
| tekum is the only ternary float format of S-T-27 | The ternary kind does not mix with the binary; one format suffices until a second standard appears |
| Negation via TINV | The sign is built into the encoding; no carries — consistent with the target arithmetic |
| Conversion to the binary kind is forbidden | Different number systems and rounding semantics; the detour through an integer is a conscious one |
| NaR in if is R, not the third arm | Zero is a defined value; conflating it with "undefined" contradicts transparency; a decision of the language specification |
| Pinning version v1 | The format is in preprint state; an anchor is cheaper than a migration (7.5) |
| Oracle: tritlib | Independent verification, not self-verification against the project's own VM (7.6) |
