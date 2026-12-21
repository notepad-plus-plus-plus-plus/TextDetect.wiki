# Getting Started

First use of TextDetect from Rust, C and C++.

## Rust

Add the crate:

```toml
[dependencies]
textdetect = "0.1"
```

One-shot detection:

```rust
use textdetect::{detect, detect_encoding};

fn main() {
    let bytes = std::fs::read("some-file.txt").unwrap();

    // Just the answer:
    match detect_encoding(&bytes) {
        Some("ASCII") => println!("plain ASCII"),
        Some(enc) => println!("detected {enc}"),
        None => println!("unknown"),
    }

    // The ranked candidate list:
    for c in detect(&bytes) {
        println!("{:12} {:?} {:.4}", c.encoding, c.language, c.confidence);
    }
}
```

Incremental detection over streamed chunks:

```rust
use std::io::Read;
use textdetect::Detector;

fn detect_stream(r: &mut dyn Read) {
    let mut d = Detector::new();
    let mut buf = [0u8; 8192];
    loop {
        let n = r.read(&mut buf).unwrap();
        if n == 0 { break; }
        d.feed(&buf[..n]);        // call per chunk; any chunking works
    }
    d.finish();                   // finalize
    let best = d.best();
    println!("{best:?}");
}
```

A complete standalone example project (how an external crate depends
on `textdetect`) lives at
[examples/rust](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/examples/rust).

## C

TextDetect installs two native libraries. New applications use the
primary API (`textdetect.h`); existing uchardet consumers use the
compatibility API (`uchardet.h`) unchanged.

### Primary API

```c
#include <textdetect.h>
#include <stdio.h>

int main(void)
{
    textdetect_t td = textdetect_new();

    textdetect_feed(td, "\xEF\xBB\xBFHello, ", 14);  /* UTF-8 BOM + text */
    textdetect_feed(td, "\xD0\xBC\xD0\xB8\xD1\x80", 6);
    textdetect_finish(td);

    printf("%s (confidence %.2f)\n",
           textdetect_encoding(td, 0),        /* "" if unknown */
           textdetect_confidence(td, 0));
    const char *lang = textdetect_language(td, 0);  /* NULL if none */
    if (lang) printf("language: %s\n", lang);

    textdetect_reset(td);   /* reuse for another input */
    textdetect_free(td);
    return 0;
}
```

Compile against an installed package (see
[Integration](Integration)):

```sh
cc $(pkg-config --cflags --libs textdetect) app.c -o app
```

### Compatibility API (existing uchardet users)

```c
#include <uchardet.h>

uchardet_t ud = uchardet_new();
uchardet_handle_data(ud, buf, len);
uchardet_data_end(ud);
const char *cs = uchardet_get_encoding(ud, 0);
uchardet_delete(ud);
```

Link with `-luchardet`. Nothing else changes: same header, same
symbols, same SONAME (`libuchardet.so.0`).

## C++

Both headers are C++-safe (`extern "C"` guards). RAII ownership:

```cpp
#include <textdetect.h>
#include <memory>
#include <string>

struct Free {
    void operator()(textdetect_t td) const noexcept { textdetect_free(td); }
};

int main()
{
    std::unique_ptr<textdetect, Free> td(textdetect_new());
    textdetect_feed(td.get(), data, len);      // feed per chunk
    textdetect_finish(td.get());               // finalize

    // Copy strings out before the next mutating call:
    std::string enc{textdetect_encoding(td.get(), 0)};
    float conf = textdetect_confidence(td.get(), 0);
}
```

Copy strings out before the next mutating call — see
[C API](C-API) for the exact lifetime rules.

## Command-line tool

`cargo build --release` also produces a `textdetect` CLI mirroring the
upstream `uchardet` tool:

```sh
$ textdetect --verbose letter.txt
SHIFT_JIS / ja (1.000000)
```

## Next steps

- [Rust API](Rust-API) / [C API](C-API) — full references.
- [Supported Encodings](Supported-Encodings) — what is detected.
- [Integration](Integration) — CMake, pkg-config, static linking.
