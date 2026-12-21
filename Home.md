# TextDetect

TextDetect is a character encoding detection library. It identifies the
encoding of arbitrary byte streams — the Unicode formats, ISO-2022
escape charsets, multi-byte CJK encodings and 35 single-byte legacy
charsets across 40+ languages — and reports ranked candidates with
per-candidate confidence and language identification.

The engine is written in safe Rust (`#![forbid(unsafe_code)]`, zero
runtime dependencies). Its behaviour was differentially certified
bit-exact against a pinned upstream reference
([uchardet](https://gitlab.freedesktop.org/uchardet/uchardet) `06029ec`)
wherever that reference's behaviour is defined.

## Supported interfaces

| Interface | Library / crate | Use it when |
| --- | --- | --- |
| Rust | `textdetect` crate | Rust applications |
| C, primary API | `libtextdetect` (`textdetect.h`, `textdetect_*`) | new C/C++ applications |
| C, uchardet-compatible API | `libuchardet` (`uchardet.h`, `uchardet_*`) | existing uchardet consumers — a drop-in, link- and SONAME-compatible replacement |

Both native libraries wrap one engine; there is exactly one detector
implementation.

## In this wiki

- [Getting Started](Getting-Started) — install and first use from
  Rust, C and C++.
- [Rust API](Rust-API) — core types, one-shot and incremental
  detection, candidates, weighting, guarantees.
- [C API](C-API) — both native APIs, headers, ownership and lifetime
  rules, null handling, examples.
- [Detection Architecture](Detection-Architecture) — how the engine
  works: input states, probers, statistical models, candidate
  selection.
- [Supported Encodings](Supported-Encodings) — the verified encoding
  families and their limitations.
- [Build from Source](Build-from-Source) — requirements, toolchains,
  commands, platform notes.
- [Integration](Integration) — Cargo, CMake, pkg-config, shared and
  static linking, Windows.
- [Performance](Performance) — reproducible methodology and measured
  results.
- [Testing and Compatibility](Testing-and-Compatibility) —
  differential testing, corpus validation, fuzzing, the pinned
  reference, known differences.
- [Contributing](Contributing) — repository workflow, conventions,
  expectations.
- [Licensing and Attribution](Licensing-and-Attribution) — licenses,
  third-party obligations, binary distribution duties.

## Quick facts

- Deterministic: same bytes + same chunking → identical candidates,
  ordering and exact `f32` confidences.
- Incremental or one-shot; detectors are reusable, independent and
  thread-movable.
- Encoding names are iconv-compatible.
- Language weighting can bias ranking towards a known language.
- Linux and Windows x86_64 are CI-verified; aarch64/macOS build with
  the standard toolchain.

## Repository

<https://github.com/notepad-plus-plus-plus-plus/TextDetect>
([README](https://github.com/notepad-plus-plus-plus-plus/TextDetect#readme),
[technical docs](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/docs))
