# Build from Source

## Requirements

| Component | Version | Needed for |
| --- | --- | --- |
| Rust toolchain | 1.88+ (verified MSRV; edition 2024, let-chains) | everything |
| CMake | 3.16+ | native libraries, install, consumers |
| C/C++ toolchain | GCC/Clang, or MSVC (VS 2022, x64) | C/C++ tests and consumers |
| git | any | the upstream differential (CI and local parity runs) |

`rustup` users get the right toolchain from `rust-toolchain.toml`
automatically. No Rust dependencies — the engine builds offline.

## Quick build

```sh
# Rust library + CLI:
cargo build --release

# Native C libraries (both):
cargo build --release -p textdetect-capi -p uchardet-compat

# Full test battery:
cargo test --workspace --all-targets

# Complete native pipeline (consumers + upstream differential +
# CMake install + pkg-config + static + packaging checks):
bash ci/abi-linux.sh
```

Artifacts appear in `target/release/`:

- `libtextdetect.so` / `textdetect.dll` (+ `.a` / `_static.lib`)
- `libuchardet.so` / `uchardet.dll` (+ `.a` / `_static.lib`)
- `textdetect` (CLI)

## CMake build and install

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure      # in-tree C/C++ consumers
cmake --install build --prefix /your/prefix
```

Install layout (all consumers need afterwards is the prefix):

```
include/  textdetect.h, uchardet.h, uchardet/uchardet.h
lib/      libtextdetect.so.0.0.1 (+.so.0, +.so), libuchardet.so.0.0.1 (+.so.0, +.so),
          libtextdetect.a, libuchardet.a, cmake/TextDetect/, pkgconfig/*.pc
bin/      textdetect.dll, uchardet.dll                     (Windows)
share/licenses/textdetect/                                (license texts)
```

## Platform notes

- **Linux (x86_64)**: everything above; CI-verified.
- **Windows (x64, MSVC)**: use `pwsh ci/abi-windows.ps1`. The script
  enters the VS developer shell itself; no manual vcvars needed.
  CI-verified.
- **macOS / aarch64 variants**: the build scripts handle the standard
  cases (`install_name libtextdetect.0.dylib`, etc.) but are **not
  CI-verified** — treat as build-only support.

## Release packaging

```sh
bash scripts/package-release.sh
# dist/textdetect-<version>-<target>.tar.gz   (Linux/macOS)
# dist/textdetect-<version>-<target>.zip      (Windows)
```

The archive contains the full install tree, README, technical docs and
source examples.

## Docker-free local differential (optional)

The upstream reference (oracle) is cloned at the pinned revision
`06029ec3340cdf6bf9a6a537dafb3f39eda0560e` by the CI scripts; the
committed golden tests run without it.
