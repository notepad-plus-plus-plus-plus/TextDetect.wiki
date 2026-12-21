# Building

How to build, install and link TextDetect.

## Requirements

| Tool | Needed for | Version |
| --- | --- | --- |
| Rust | everything | 1.88+ (edition 2024) |
| CMake + C/C++ compiler (GCC/Clang or MSVC) | native libraries, C/C++ tests, install | CMake 3.16+ |

The Rust engine itself needs nothing but Cargo. The CMake layer is
only for building the native libraries and running the C test
suites.

## Build commands

```sh
# Rust: library + CLI
cargo build --release

# Native libraries (libtextdetect + libuchardet, shared and static)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

# Install (headers, libraries, CMake package, pkg-config files)
cmake --install build --prefix /your/prefix
```

What gets installed:

```
<prefix>/include/textdetect.h
<prefix>/include/uchardet.h
<prefix>/lib/libtextdetect.so.0.0.1   (+ .so.0, .so symlinks)
<prefix>/lib/libuchardet.so.0.0.1     (+ .so.0, .so symlinks)
<prefix>/lib/libtextdetect.a, libuchardet.a          (static)
<prefix>/lib/cmake/TextDetect/TextDetectConfig.cmake
<prefix>/lib/pkgconfig/textdetect.pc, uchardet.pc
<prefix>/share/licenses/textdetect/
```

On Windows the DLLs land in `<prefix>/bin` with import libraries in
`<prefix>/lib` (`textdetect.lib`, `uchardet.lib`).

## Tests

```sh
cargo test --workspace --all-targets     # engine + FFI + parity suites
bash ci/abi-linux.sh                     # Linux: C/C++ consumers,
                                         # differential suite, install checks
pwsh ci/abi-windows.ps1                  # Windows equivalent
```

## Linking

### CMake

```cmake
find_package(TextDetect REQUIRED)

target_link_libraries(app PRIVATE TextDetect::TextDetect)
# or: TextDetect::uchardet               compatibility interface
# or: TextDetect::TextDetectStatic       static variants
```

### pkg-config

```sh
cc app.c $(pkg-config --cflags --libs textdetect) -o app
cc app.c $(pkg-config --cflags --libs uchardet) -o app    # compat
```

### Manual

```sh
cc -I<prefix>/include app.c <prefix>/lib/libtextdetect.a -lpthread -lm -o app
```

A complete external consumer project (both APIs, C and C++) lives at
[`examples/cmake-consumer`](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/examples/cmake-consumer)
— CI builds it against a clean install on every push.

## Platform notes

- **Linux x86_64**: CI-verified — tests, both libraries, CMake
  install, pkg-config, static linking, the full differential suite.
- **Windows x86_64 (MSVC)**: the same, verified in CI.
- **Other targets** (aarch64, macOS): build with the standard
  toolchain; not CI-verified.

The engine is platform-independent pure Rust; only the CMake layer
cares about the platform.

## Release packaging

`bash scripts/package-release.sh` builds the release archives
(libraries for Linux and Windows, headers, CMake package, examples,
license texts) into `dist/`.
