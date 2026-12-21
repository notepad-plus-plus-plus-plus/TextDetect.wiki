# TextDetect

TextDetect is a character encoding detection library. You give it
bytes — a file, a buffer, a stream — and it tells you what character
encoding they are in, with a ranked list of candidates and a
confidence for each. Where the encoding implies a language, it
reports that too.

The engine is written in safe Rust, has zero runtime dependencies,
never panics on any input, and always gives the same answer for the
same bytes.

## What it detects

| Family | Encodings |
| --- | --- |
| Unicode | UTF-8, UTF-16 (BOM), UTF-32 (BOM) |
| Multi-byte CJK | SHIFT_JIS, EUC-JP, GB18030, UHC, BIG5, EUC-TW, Johab |
| Escape charsets | HZ-GB-2312, ISO-2022-CN, ISO-2022-JP, ISO-2022-KR |
| Single-byte legacy | 35 charsets (windows-125x, ISO-8859-x, KOI8-R, IBM8xx, MAC-*, CP737, GEORGIAN-*, TIS-620, VISCII) across 40+ languages |

Full list with the reported names and quirks: [Features](Features).

## Ways to use it

- From **Rust**: the `textdetect` crate.
- From **C or C++**: the `libtextdetect` native library with a clean
  `textdetect_*` C API.
- Already using **uchardet**? The same install also provides a
  `libuchardet` drop-in with the `uchardet_*` symbols — your code
  compiles, links and runs unchanged. See [API](API#compatibility-interface).

## Quick links

- [Getting Started](Getting-Started) — install it, detect your first file.
- [Features](Features) — everything the detector can do.
- [API](API) — the Rust API and the C API.
- [Building](Building) — build, install, link.
- [Internals](Internals) — how detection actually works.
- [Contributing](Contributing) — run the tests, send changes.
- [License](License) — what license applies to what.

## Quick facts

- Deterministic: same bytes + same chunks → same candidates, same
  order, same confidences down to the exact float bits.
- Incremental or one-shot, any chunk size; detectors are reusable.
- A detector instance is about 1 KiB, no per-byte allocations.
- Encoding names are iconv-compatible.
