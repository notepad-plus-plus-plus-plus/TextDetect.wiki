# Detection Architecture

How the TextDetect engine works. The engine is
[`crates/textdetect`](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/crates/textdetect/src)
— safe Rust, `#![forbid(unsafe_code)]`, no global state: a `Detector`
is a self-contained value.

## Orchestration (`universal.rs`)

`UniversalDetector` is the entry point (port of `nsUniversalDetector`)
and implements the streaming lifecycle:

1. **BOM check** — the first non-empty buffer is tested for `EF BB BF`
   (UTF-8), `FE FF` / `FF FE` (UTF-16), `FF FE 00 00` / `00 00 FE FF`
   (UTF-32). A BOM is an immediate shortcut result at confidence
   0.99; the UTF-16/UTF-32 names deliberately do not state endianness
   (reference behaviour).
2. **Input-state classification** — every byte is scanned:
   - a high byte (≥ 0x80, excluding NBSP) switches the detector to
     *high-byte mode* and starts the multi-byte and single-byte group
     probers;
   - ESC (0x1B) or HZ `~{` in pure-ASCII input switches to
     *escape mode* and starts the escape prober;
   - NBSP (0xA0) in otherwise-ASCII input is latched as the
     "ASCII + NBSP → ISO-8859-1" exception.
3. **Prober dispatch** — per state: escape prober (ISO-2022 family),
   MBCS group + SBCS group (high-byte mode).
4. **Finalization (`finish`/`data_end`)** — takes the decision:
   shortcut result, or the plain-ASCII / ISO-8859-1 call (made here,
   never per chunk — upstream bug 101204), or the group candidates
   above the reporting threshold.

## Probers

Each prober consumes bytes (or filtered views of them), tracks a
`ProbingState` (`Detecting` / `FoundIt` / `NotMe`) and reports
`Candidate { encoding, language, confidence }` values.

### Multi-byte group (`mbcs.rs`, 8 probers)

- **State machines** (`sm.rs`, generated models in `data/sm.rs`):
  Shift-JIS, EUC-JP, EUC-KR, GB18030, Big5, EUC-TW, Johab each run a
  coding state machine over the raw bytes; illegal sequences reject
  the prober.
- **UTF-8** decodes code points (the only MBCS prober that does) and
  feeds 38 Unicode language models plus the CJK script-count detector
  (`lang_detect.rs`). Its confidence follows the reference's 0.5ⁿ
  curve with a >256-multibyte-char shortcut.
- **Character frequency analysis** (`chardist.rs`, tables in
  `data/freq.rs`): two-byte characters are mapped to per-encoding
  frequency orders; the ratio of frequent characters yields the
  confidence, capped at 0.7. Used by Shift-JIS, EUC-JP, EUC-KR,
  GB18030, EUC-TW; Johab goes through composition tables to EUC-KR
  order.
- **Japanese context analysis** (`jpcntx.rs`, the 83×83 hiragana
  table in `data/jp_context.rs`): two-character hiragana sequences
  score Shift-JIS and EUC-JP.
- The **Big5 prober** (2022-era rewrite upstream) uses a category
  counter instead of distribution analysis.

### Single-byte group (`sbcs.rs`, 122 entries)

120 sequence models over 35 charsets (windows-125x, ISO-8859-x, KOI8,
IBM8xx, MAC-*, CP737, GEORGIAN-*, TIS-620, VISCII): each maps bytes
to character orders, scores two-character sequences against a
precedence matrix, and has positive (0.95) and negative (0.05)
shortcut thresholds. The **Hebrew prober** disambiguates
WINDOWS-1255 vs ISO-8859-8 with final-letter analysis; a similar
path covers IBM-862. The `filter_without_english_letters` input
filter drops English words and lone symbols before scoring.
The Latin-1 prober is ported but disabled, exactly like the
reference.

### Escape prober (`esc.rs`)

ISO-2022 escape sequences select HZ-GB-2312, ISO-2022-CN,
ISO-2022-JP or ISO-2022-KR; reports carry the encoding's language.

## Candidate collection and ranking (engine `lib.rs`)

Probers report into the public `Detector`, which deduplicates by
`(encoding, language)` — a re-report replaces an existing entry only
when strictly more confident — and inserts by descending confidence
(after equal entries). `weigh_candidates` re-ranks with language
weights when weighting is active. The weighed list survives `reset`
(reference-observable quirk, preserved).

## Generated data (`data/`)

All numeric models are generated data tables, mechanically ported
from the reference's generated tables and covered by MPL-1.1 with
per-file provenance headers:

| File | Content |
| --- | --- |
| `data/sm.rs` | 11 state-machine models (MBCS + escape) |
| `data/freq.rs` | 5 character-frequency tables (JIS, EUCKR, GB2312, EUCTW, Johab) |
| `data/jp_context.rs` | 83×83 hiragana context table |
| `data/lang_models/` | 38 Unicode language models + 120 single-byte sequence models |

## FFI boundary

The C libraries never touch the engine directly: they wrap the shared
FFI layer (`textdetect-ffi`: handle management, string interning,
defensive null handling, panic containment), which is the only place
— with the two thin wrapper crates — where `unsafe` exists in the
workspace. See [C API](C-API).

## Reading the reference alongside

The engine is written to be understood on its own; each module header
records which reference component it corresponds to (e.g. `nsMBCSGroupProber`)
and which verified quirks are preserved, so parity claims are
traceable without reverse-engineering.
