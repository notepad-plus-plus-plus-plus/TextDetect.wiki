# Contributing

## Getting set up

```sh
git clone https://github.com/notepad-plus-plus-plus-plus/TextDetect.git
cd TextDetect
```

Work happens on the `develop` branch.

## Building and running the tests

```sh
cargo build --workspace

cargo test --workspace --all-targets    # engine, FFI, parity, regression
```

The full native check (C/C++ consumers, the differential suite
against the reference oracle, CMake install, pkg-config):

```sh
bash ci/abi-linux.sh        # Linux
pwsh ci/abi-windows.ps1     # Windows
```

You need Rust 1.88+, CMake and a C/C++ compiler for the native parts.

## Before you submit

Run the checks CI runs:

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --all-targets
```

Keep the diff focused: one fix or one feature per change, tests
included.

## Changing detection behaviour

Detection behaviour is pinned by two kinds of tests:

- **The parity suites** (`crates/textdetect/tests/`) pin exact
  candidate lists, ordering and confidence bits against the
  established behaviour of this detector family.
- **The differential suite** (`ci/abi-*.sh`) compares the
  compatibility ABI against a pinned reference build, byte for byte,
  across ~120 chunking/lifecycle schedules per input.

If your change intentionally alters detection results, the parity
expectations must be updated in the same commit, and you need to
explain what changed and why — the differential suite must still
pass or the divergence must be justified and documented in
`docs/compatibility.md`.

Performance changes: measure before and after with the same workload
and build settings (`BENCH=1 cargo bench`, see
[docs/benchmarks.md](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/docs/benchmarks.md)).
Keep portable code paths.

## Reporting bugs

Open an
[issue](https://github.com/notepad-plus-plus-plus-plus/TextDetect/issues)
with: what you fed the detector, what you expected, what you got.
A byte-level sample (or a hex dump) of the input is the single most
useful thing you can attach.
