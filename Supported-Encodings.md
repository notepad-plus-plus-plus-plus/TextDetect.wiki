# Supported Encodings

The verified list of encoding families TextDetect detects. This page
mirrors the actual implementation and its tests — nothing here is
aspirational.

## Unicode

| Encoding | Detection | Reported name | Notes |
| --- | --- | --- | --- |
| UTF-8 | state machine + 38 language models + CJK detector | `UTF-8` | language via the models (`ru`, `zh`, …) |
| UTF-16 | BOM (`FE FF` / `FF FE`) | `UTF-16` | name carries **no endianness** (reference behaviour) |
| UTF-32 | BOM LE/BE (`FF FE 00 00` / `00 00 FE FF`) | `UTF-32` | no endianness in the name |

BOM recognition requires the first non-empty chunk to be ≥ 3 bytes
(≥ 4 for the UTF-32 forms) — a preserved reference quirk.

## Multi-byte CJK

| Encoding | Reported name | Mechanism |
| --- | --- | --- |
| Shift-JIS | `SHIFT_JIS` | state machine, JIS frequency table, hiragana context |
| EUC-JP | `EUC-JP` | state machine, JIS frequency table, hiragana context |
| GB18030 | `GB18030` | state machine, GB2312 frequency table |
| EUC-KR content | `UHC` | state machine, EUC-KR frequency table (reference reports UHC) |
| Big5 | `BIG5` | 2022-era category-counter prober |
| EUC-TW | `EUC-TW` | state machine, EUC-TW frequency table |
| Johab | `Johab` | state machine; frequency via composition to EUC-KR order |

## Single-byte legacy (35 charsets, 120 sequence models)

windows-1250/1251/1252/1253/1255/1256/1257/1258,
ISO-8859-1/2/3/4/5/6/7/8/9/10/11/13/15/16, KOI8-R, IBM852/855/862/865/866,
MAC-CENTRALEUROPE, MAC-CYRILLIC, CP737, GEORGIAN-ACADEMY,
GEORGIAN-PS, TIS-620, VISCII.

The Hebrew path additionally disambiguates logical vs visual
(WINDOWS-1255 vs ISO-8859-8, IBM-862 similarly) via final-letter
analysis. Latin-1 is ported but disabled, exactly like the reference
(upstream commit d6c5c26) — it is not part of the default pipeline.

## Escape charsets

HZ-GB-2312, ISO-2022-CN, ISO-2022-JP, ISO-2022-KR — recognized from
ESC sequences (and the HZ `~{` marker); results carry the encoding's
language (`zh`/`zh`/`ja`/`ko`).

## Languages

38 Unicode language models on the UTF-8 path: ar be bg ca cs da de
el en eo es et fi fr ga he hi hr hu it ka lt lv mk mt no pl pt ro ru
sk sl sr sv th tr uk vi — plus the CJK script-count detector for
ko/zh/ja. The single-byte and CJK probers report their charset's
historical language (e.g. KOI8-R → `ru`).

## Known limitations (inherited from the reference, reproduced faithfully)

- **BOM-less UTF-16/UTF-32 is not detected** beyond the high-byte
  heuristics the reference performs. Japanese BOM-less UTF-16
  legitimately detects as UTF-8 (upstream's own tests mark this
  known-broken; TextDetect matches).
- **windows-1252 vs ISO-8859-1 on identical byte sequences** cannot
  be distinguished by construction (no 0x80–0x9F bytes); left to
  callers, like the reference.
- Short samples can be genuinely ambiguous; the reference's answers
  are reproduced exactly (see
  [Testing and Compatibility](Testing-and-Compatibility) for the
  known-broken list).

## Encoding names

All names are iconv-compatible. The complete name mapping is exercised
by the committed golden tests (`crates/textdetect/tests/parity.rs`)
against the 158-file corpus.
