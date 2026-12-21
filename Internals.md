# Internals

How detection actually works, for anyone who wants to understand or
contribute to the engine. The code lives in
[`crates/textdetect/src`](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/crates/textdetect/src) —
safe Rust, `#![forbid(unsafe_code)]`, no global state: a `Detector`
is a self-contained value you own.

## The big picture

```
        feed(bytes)
            │
            ▼
   ┌────────────────────┐     BOM? ─── yes ──► shortcut result (0.99)
   │ UniversalDetector   │
   │  (universal.rs)     │     classifies every byte:
   └────────────────────┘       high byte → high-byte mode
            │                   ESC / ~{ in ASCII → escape mode
            ▼
   ┌─────────────────────────────────────────────┐
   │ probers, running in parallel on the input:   │
   │  • escape prober   (esc.rs)                  │
   │  • MBCS group      (mbcs.rs, 8 probers)      │
   │  • SBCS group      (sbcs.rs, 122 entries)    │
   └─────────────────────────────────────────────┘
            │  each reports Candidate { encoding, language, confidence }
            ▼
   ┌────────────────────┐
   │ Detector (lib.rs)   │   dedup by (encoding, language),
   │  finish()           │   sort by confidence, apply weights
   └────────────────────┘
```

`finish()` takes the final decision: the shortcut result if any, the
plain-ASCII / ISO-8859-1 call for pure-ASCII input (an NBSP byte
makes it ISO-8859-1), or every group candidate above the reporting
threshold.

## The probers

Each prober consumes bytes, tracks a state (detecting / found /
rejected) and reports candidates with confidences.

**MBCS group** — 8 probers:

- **Coding state machines** (`sm.rs`, models in `data/sm.rs`): each
  CJK encoding has a byte-class table and a state-transition table.
  An illegal byte sequence rejects that encoding's prober. This is
  cheap and decisive — most wrong encodings eliminate themselves
  within a few characters.
- **UTF-8** validates the UTF-8 structure and is the only prober
  that decodes to code points. Decoded text feeds 38 language models
  plus a CJK script classifier (`lang_detect.rs`) — that is where
  `language` on UTF-8 results comes from.
- **Character frequency** (`chardist.rs`, tables in `data/freq.rs`):
  for two-byte encodings, how often do the characters you see appear
  in real text of that language? A high ratio of frequent characters
  is strong evidence.
- **Japanese context analysis** (`jpcntx.rs`): hiragana
  two-character sequences — real Japanese hiragana has a strong
  bigram signature, which separates Shift-JIS from EUC-JP.
- **Big5** uses a category counter (symbols, frequent, rare, ...) —
  a newer approach than the frequency tables.

**SBCS group** — 122 entries over 35 charsets: every byte maps to a
language-relative *character order*, and two-character sequences are
scored against a per-language precedence matrix (`data/lang_models/`).
Languages whose common sequences match the text score high. A prober
that crosses 0.95 confidence wins immediately; below 0.05 it is
dropped. English text inside the input is filtered out before
scoring so it cannot skew the language decision.

**Hebrew** is special: WINDOWS-1255 (logical order) vs ISO-8859-8
(visual order) is decided by final-letter analysis — where the five
final-form Hebrew letters appear in words is a strong word-order
signal.

**Escape prober** — recognizes the ISO-2022 escape sequences that
introduce HZ-GB-2312, ISO-2022-CN, ISO-2022-JP and ISO-2022-KR.

## The data tables

All the numeric models live in `src/data/` as generated static
tables: 11 state machines, 5 frequency tables, the 83×83 hiragana
table, 38 language models and 120 single-byte sequence models. They
are ports of well-established tables from the Mozilla/uchardet
detector lineage (MPL-1.1, see
[LICENSE](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/THIRD-PARTY-NOTICES.md)).
Together with the algorithms they define the detector's behaviour —
including a few long-standing quirks this family of detectors is
known for (UTF-16/UTF-32 names without endianness, EUC-KR reported
as `UHC`, and friends). The tables are what the compatibility
guarantees are pinned against.

## Determinism

No floating-point ambiguity, no randomness, no clocks: confidence
arithmetic is plain `f32` in a fixed order, so the same input and
chunking always produce bit-identical results. The test suite pins
exact IEEE-754 bit patterns for this.

## The FFI boundary

The C libraries never touch the engine directly. They wrap
`textdetect-ffi` (handle management, string interning, defensive
null handling, `catch_unwind` containment), which — with the two
thin wrapper crates — is the only place `unsafe` exists in the
workspace.

## Where to start reading

| Want to understand... | Read |
| --- | --- |
| the whole flow | `universal.rs` (200 lines) |
| one family of probers | `sbcs.rs`, `mbcs.rs`, or `esc.rs` |
| the language detection | `lang_detect.rs` |
| the public surface | `lib.rs` (documented, with examples) |

Every module header notes which component of the reference lineage
it corresponds to, so behaviour claims stay traceable.
