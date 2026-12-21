# Features

What TextDetect can do. This page mirrors the actual implementation
and its tests — nothing here is aspirational.

## Supported encodings

### Unicode

| Encoding | Detection | Reported name | Notes |
| --- | --- | --- | --- |
| UTF-8 | state machine + 38 language models + CJK detector | `UTF-8` | language reported via the models (`ru`, `zh`, …) |
| UTF-16 | BOM (`FE FF` / `FF FE`) | `UTF-16` | name carries no endianness |
| UTF-32 | BOM (`FF FE 00 00` / `00 00 FE FF`) | `UTF-32` | name carries no endianness |

BOM recognition requires the first non-empty chunk to be at least
3 bytes (4 for the UTF-32 forms). Feed your stream in reasonable
chunks and this is never an issue.

### Multi-byte CJK

| Encoding | Reported name | Mechanism |
| --- | --- | --- |
| Shift-JIS | `SHIFT_JIS` | state machine, JIS frequency table, hiragana context analysis |
| EUC-JP | `EUC-JP` | state machine, JIS frequency table, hiragana context analysis |
| GB18030 | `GB18030` | state machine, GB2312 frequency table |
| EUC-KR content | `UHC` | state machine, EUC-KR frequency table |
| Big5 | `BIG5` | category-counter prober |
| EUC-TW | `EUC-TW` | state machine, EUC-TW frequency table |
| Johab | `Johab` | state machine; frequency via composition to EUC-KR order |

### Escape charsets

HZ-GB-2312, ISO-2022-CN, ISO-2022-JP, ISO-2022-KR — detected from
their ISO-2022 escape sequences, with the language reported.

### Single-byte legacy (35 charsets)

windows-1250/1251/1252/1253/1255/1256/1257/1258,
ISO-8859-1/2/3/4/5/6/7/8/9/10/11/13/15/16, KOI8-R, IBM852/855/862/865/866,
MAC-CENTRALEUROPE, MAC-CYRILLIC, CP737, GEORGIAN-ACADEMY,
GEORGIAN-PS, TIS-620, VISCII — 120 sequence models over 40+
languages. Hebrew includes the logical vs visual order decision
(WINDOWS-1255 vs ISO-8859-8, IBM862 likewise).

Pure ASCII is reported as `ASCII`; ASCII plus a non-breaking space
becomes `ISO-8859-1`.

All encoding names are iconv-compatible.

## Incremental detection

Feed bytes in any chunking — one big buffer, fixed chunks, byte by
byte, uneven stream chunks. The reported candidates and the
ASCII/ISO-8859-1 decision do not depend on the chunk boundaries.
(The single-byte confidence values themselves can vary with
segmentation, exactly like every detector in this family — the
top-level answer stays stable.)

Detectors are reusable: `reset()` and feed again. No reallocation,
state is reused.

## Candidate results

Every detection returns a ranked list, not a single guess:

```rust
for c in detector.candidates() {
    println!("{:10} {:?} {:.3}", c.encoding, c.language, c.confidence);
}
```

- Sorted by descending confidence; `best()` is candidate 0.
- Each candidate: encoding name, optional language, confidence in
  `0.0..=1.0`.
- Confidence is a relative ranking score for one detection, not a
  calibrated probability.
- Candidates below the reporting threshold are not included; empty
  input reports nothing at all.

## Language identification

On the UTF-8 path, 38 Unicode language models plus a CJK script
classifier report the language: `ru`, `uk`, `bg`, `zh`, `ja`, `ko`,
`th`, `vi`, `el`, `he`, `ar`, and the Latin-script languages one per
model. Legacy encodings imply their language by construction
(e.g. KOI8-R → `ru`).

## Language weighting

Know something about the text? Weight the ranking:

```rust
let mut d = Detector::new();
d.weigh_language("ru", 2.0);       // boost Russian
d.feed(&bytes);
d.finish();
```

Weights multiply candidate confidences for ranking, survive
`reset()`, and can be set from C too
(`textdetect_weigh_language`).

## Determinism and safety

- Same bytes + same chunking → identical candidates, ordering and
  exact `f32` confidence bits.
- The engine never panics on any input (fuzz-verified) and contains
  no `unsafe` code.
- Bounded, input-independent memory: ~1 KiB per detector, no
  per-byte allocations.
- `Detector` is `Send` + `Sync`; use independent detectors on
  multiple threads freely.

## C and C++ interface

The same engine ships as `libtextdetect` with a documented C API,
plus a drop-in compatibility interface for existing `uchardet_*`
consumers. See [API](API).
