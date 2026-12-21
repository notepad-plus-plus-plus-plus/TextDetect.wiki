# Rust API

The public Rust API lives in the `textdetect` crate (the engine:
`crates/textdetect`). It is safe Rust end to end — no raw pointers, no
C-style error codes.

## Core types

```rust
pub struct Candidate {
    pub encoding:  &'static str,        // iconv-compatible name
    pub language:  Option<&'static str>,// e.g. Some("ru")
    pub confidence: f32,                // 0.0..=1.0
}

pub struct Detector { /* opaque */ }
```

Confidence is a relative score for ranking the candidates of one
detection — not a calibrated probability. Candidates are sorted by
descending confidence; candidates below the reporting threshold are
not included.

## One-shot functions

```rust
use textdetect::{detect, detect_encoding};

let candidates = detect(bytes);           // Vec<Candidate>, ranked; empty = unknown
let enc        = detect_encoding(bytes);  // Option<&'static str>, the best encoding
```

## The reusable detector

```rust
use textdetect::Detector;

let mut d = Detector::new();
d.feed(&chunk1)          // &mut self, returns &mut Self (chainable);
 .feed(&chunk2);         // empty slices are no-ops
d.finish();              // finalize; results become available

d.candidates()           // &[Candidate] — the ranked list
 .best()                 // Option<&Candidate>
 .n_candidates();        // usize — the current detection's count
```

- `feed` can be called any number of times with any chunking; the
  BOM shortcut needs the first non-empty chunk to be ≥ 3 bytes (4 for
  UTF-32 forms) — a preserved reference quirk.
- `finish` takes the final decision (the ASCII / ISO-8859-1 decision
  happens here, never per chunk, so the family-level answer does not
  depend on chunking).
- `reset` clears results and prepares the detector for new input.
  Language weights survive a reset.

## Language weighting

Bias ranking towards (or away from) a language:

```rust
let mut d = Detector::new();
d.weigh_language("ru", 0.5);      // candidates in Russian: confidence × 0.5
d.set_default_weight(1.2);        // everything without an explicit weight
d.feed(&bytes);
d.finish();
```

Reference behaviours preserved:

- Calling `weigh_language` (even with a name that matches nothing)
  switches `candidates()` to the *weighed* ranking.
- `set_default_weight` alone does **not** activate weighed ranking.
- After `reset` with weights active, `candidates()` keeps returning
  the previously weighed list until new results arrive, while
  `n_candidates()` already reports 0 — the documented reference quirk
  (there it is a use-after-free; here it is safe and identical in
  observable values).

## Guarantees

- **Determinism**: same bytes, same chunk schedule → identical
  candidates, ordering, languages and exact `f32` confidence bits.
- **Thread-safety**: `Detector` is `Send` + `Sync` (plain owned data).
  Independent detectors share no state; concurrent feeding of one
  detector is prevented by the borrow checker.
- **No panics on input**: arbitrary bytes are safe to feed (fuzz
  verified); `detect`/`feed`/`finish`/`reset` do not panic.
- **Bounded memory**: ~1 KiB detector state; no per-fed-byte
  allocation beyond prober state.

## Semantics worth knowing

- Pure ASCII reports `"ASCII"` at 0.99. ASCII + NBSP (0xA0) reports
  `"ISO-8859-1"` (the NBSP exception).
- UTF-16/UTF-32 are detected from their BOMs; the reported names do
  not state endianness (reference behaviour).
- EUC-KR content is reported as `UHC`; Shift-JIS as `SHIFT_JIS`;
  Big5 as `BIG5` — iconv-compatible names.
- BOM-less UTF-16/UTF-32 is not detected beyond the high-byte
  heuristics the reference performs (Japanese BOM-less UTF-16
  legitimately detects as UTF-8).
- Empty input reports no candidates.

## Version

`textdetect::VERSION` is the semver of the crate
(`env!("CARGO_PKG_VERSION")`).

Full rustdoc: `cargo doc --open` in the repository.
