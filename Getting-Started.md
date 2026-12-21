# Getting Started

Detect your first encoding in a couple of minutes.

## Install

From Rust, add the crate:

```toml
[dependencies]
textdetect = "0.1"
```

From C or C++, build and install the native library once (needs a
Rust toolchain at build time only — consumers need none):

```sh
git clone https://github.com/notepad-plus-plus-plus-plus/TextDetect.git
cd TextDetect
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build --prefix /usr/local   # or your prefix
```

## First Rust example

```rust
use textdetect::{detect_encoding, Detector};

fn main() {
    let bytes = std::fs::read("example.txt").unwrap();

    // Just the answer:
    match detect_encoding(&bytes) {
        Some(enc) => println!("detected {enc}"),
        None => println!("unknown"),
    }

    // Or the full ranked candidate list:
    let mut d = Detector::new();
    d.feed(&bytes);
    d.finish();
    for c in d.candidates() {
        println!("{:10} {:?} {:.3}", c.encoding, c.language, c.confidence);
    }
}
```

Typical output for a Russian UTF-8 file:

```
UTF-8      Some("ru") 0.978
UTF-8      Some("uk") 0.897
UTF-8      Some("bg") 0.792
```

Short texts are genuinely ambiguous — the candidate list lets you
decide instead of hiding it.

## Incremental detection

Feeding a stream in chunks works the same as one big call:

```rust
use std::io::Read;
use textdetect::Detector;

fn detect_stream(reader: impl Read) -> Option<String> {
    let mut d = Detector::new();
    let mut buf = [0u8; 8192];
    loop {
        match reader.read(&mut buf) {
            Ok(0) => break,
            Ok(n) => d.feed(&buf[..n]),
            Err(_) => return None,
        }
    }
    d.finish();
    d.best().map(|c| c.encoding.to_string())
}
```

The result does not depend on how you split the input.

## First C example

```c
#include <stdio.h>
#include <textdetect.h>

int main(void) {
    FILE *f = fopen("example.txt", "rb");
    char buf[65536];
    size_t n = fread(buf, 1, sizeof buf, f);

    textdetect_t td = textdetect_new();
    textdetect_feed(td, buf, n);
    textdetect_finish(td);

    printf("%s\n", textdetect_encoding(td, 0));  /* "" if unknown  */
    printf("%s\n", textdetect_language(td, 0));  /* NULL if none   */

    textdetect_free(td);
    fclose(f);
    return 0;
}
```

Compile and link with pkg-config:

```sh
cc app.c $(pkg-config --cflags --libs textdetect) -o app
```

Or with CMake:

```cmake
find_package(TextDetect REQUIRED)
target_link_libraries(app PRIVATE TextDetect::TextDetect)
```

More linking recipes (static libraries, MSVC, the compatibility
interface): [Building](Building) and
[docs/integration.md](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/docs/integration.md).

## Command line

The repository also builds a small CLI:

```sh
cargo run --release --bin textdetect file1.txt file2.txt
# file1.txt: UTF-8
# file2.txt: WINDOWS-1251
```
