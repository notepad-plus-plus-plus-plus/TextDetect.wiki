# Contributing

## Workflow

- Development happens on the `develop` branch; `main` tracks releases.
  Push normal fast-forward updates; never force-push.
- Keep commits focused: one behaviour change, one fix, or one
  refactor per commit, with a message that explains *why*.
- Small, reviewable PRs. Every PR must keep the full battery green
  (see below).

## The one hard rule: behaviour changes need differential evidence

TextDetect's value proposition is verified behaviour. If your change
alters detection behaviour (candidates, ordering, languages,
confidences for any defined input):

1. Run the ABI differential against the pinned upstream reference
   (`bash ci/abi-linux.sh`) and the committed golden suites.
2. If you are *fixing* a divergence from the reference, show the
   differential evidence — before and after.
3. If you are *intentionally* diverging (e.g. fixing an upstream
   memory-safety defect), document it in
   `docs/c-abi.md` (Divergences) and add a regression test.

Never weaken, delete or loosen a parity test to make a suite green.

## Before submitting

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --all-targets
bash ci/abi-linux.sh        # or pwsh ci/abi-windows.ps1 on Windows
```

CI runs the same battery on Linux and Windows; both must pass.

## Code conventions

- **Engine (`crates/textdetect`)**: safe Rust only
  (`#![forbid(unsafe_code)]` — non-negotiable), zero dependencies,
  edition 2024. Keep modules mapped to their reference counterparts
  in the doc comments (e.g. `nsMBCSGroupProber`) and record preserved
  quirks where they live.
- **FFI layer (`textdetect-ffi`, the two wrapper crates)**: the only
  `unsafe` in the workspace. Keep the boundary minimal: validate,
  delegate, contain panics. Document the safety invariant on every
  `unsafe` item.
- **Generated data (`src/data/`)**: never edit by hand — these are
  mechanically ported tables under MPL-1.1; changes go through the
  generation tooling and must state provenance.
- No new runtime dependencies without strong justification; the
  engine stays dependency-free.
- Tests: new behaviour needs a test; new C ABI surface needs a
  consumer check in `c-tests/` and a symbol-list update
  (`symbols.txt` + CI expectations).

## Documentation expectations

Changes that affect users must update: the README (if
user-visible), the wiki page concerned, `docs/` technical docs, and
the header doc-comments (`textdetect.h`) — keeping claims tied to
reproducible results.

## Reporting bugs

Open an issue with: the input bytes (hex), the expected vs actual
result, the TextDetect version, and — if detection behaviour is
wrong — what the pinned upstream reference reports for the same
input. Differential evidence turns a dispute into a fix.
