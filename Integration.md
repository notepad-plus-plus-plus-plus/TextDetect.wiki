# Integration

Consuming TextDetect from build systems. The installed package is
self-contained: consumers need no Rust toolchain and no knowledge of
the workspace layout.

## Cargo (Rust)

```toml
[dependencies]
textdetect = "0.1"
```

An external consumer example lives at
[examples/rust](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/examples/rust).

## CMake

After installing TextDetect to a prefix:

```cmake
find_package(TextDetect REQUIRED)

add_executable(app main.c)
target_link_libraries(app PRIVATE TextDetect::TextDetect)
```

Available imported targets:

| Target | What it links |
| --- | --- |
| `TextDetect::TextDetect` | shared primary library (`libtextdetect`) |
| `TextDetect::TextDetectStatic` | static primary library |
| `TextDetect::uchardet` | shared compatibility library (`libuchardet`) |
| `TextDetect::uchardetStatic` | static compatibility library |

Headers come with the targets (`textdetect.h`, `uchardet.h`).
A complete external consumer project (both APIs, built by CI against
a clean install):
[examples/cmake-consumer](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/examples/cmake-consumer).

## pkg-config

```sh
cc $(pkg-config --cflags --libs textdetect) app.c -o app
cc $(pkg-config --cflags --libs uchardet)   app.c -o app   # compatibility API
```

Two `.pc` files are installed: `textdetect.pc` and `uchardet.pc`.

## Direct linking

```sh
cc -I<prefix>/include app.c -L<prefix>/lib -ltextdetect -Wl,-rpath,<prefix>/lib -o app
```

On Windows link `textdetect.lib` / `uchardet.lib` and place the DLLs
next to the executable (or rely on PATH). The CMake package handles
this automatically.

## Static linking

```sh
cc -I<prefix>/include app.c <prefix>/lib/libtextdetect.a -lpthread -lm -o app
# or the compatibility library:
cc -I<prefix>/include app.c <prefix>/lib/libuchardet.a   -lpthread -lm -o app
```

MSVC names: `textdetect_static.lib`, `uchardet_static.lib`. Both CI
pipelines compile and run static-linked consumers against clean
installs.

## Windows notes

- Import libraries: `textdetect.lib`, `uchardet.lib`; DLLs:
  `textdetect.dll`, `uchardet.dll` (installed to `bin/`).
- The MSVC and GNU ABIs work; the CI uses MSVC (VS 2022 x64).
- Mixing `__declspec` macros is unnecessary — the headers'
  `TEXTDETECT_SHARED`/`UCHARDET_SHARED` switches exist for
  applications that want explicit dllimport; by default the functions
  are plain `extern "C"`.

## Embedding in another build

Two supported routes:

1. **Install-then-consume** (recommended): build and install once,
   then use CMake/pkg-config/direct linking as above. This is what CI
   verifies.
2. **Superbuild**: use `add_subdirectory` on this repository. The
   `textdetect_native` target builds both native libraries via cargo
   and the install rules cover everything. A Rust toolchain is
   required at build time either way.

## Choice of library

- New code: prefer `libtextdetect` (`textdetect.h`).
- Existing uchardet users: `libuchardet` — nothing to change, and the
  SONAME matches upstream so even pre-compiled binaries resolve to it
  at runtime.
- Need both in one process? Possible (no symbol conflicts between
  them), but redundant: they are the same engine.

## Runtime dependencies

None. The libraries are self-contained (static Rust runtime); no
CRT beyond the platform default on Windows, no external .so deps on
Linux beyond libc.
