# API

Both APIs wrap the same engine — there is exactly one detector
implementation.

## Rust API

The crate is `textdetect`. The two entry points:

### One-shot functions

```rust
use textdetect::{detect, detect_encoding};

let candidates = detect(&bytes);            // Vec<Candidate>, ranked
let enc = detect_encoding(&bytes);          // Option<&'static str>, top answer
```

### The `Detector` type

For incremental input, reuse, and weighting:

```rust
use textdetect::Detector;

let mut d = Detector::new();

d.feed(&chunk1);          // &mut Detector, chainable: d.feed(a).feed(b)
d.feed(&chunk2);

d.finish();               // finalize: results become available

d.best();                 // Option<&Candidate>
d.candidates();           // &[Candidate], ranked by confidence
d.n_candidates();         // usize

d.reset();                // reuse the detector on new input
```

The full type reference lives in `cargo doc --open` — every method
is documented with examples. The essentials:

| Method | Meaning |
| --- | --- |
| `feed(&[u8])` | feed bytes; empty slices are no-ops |
| `finish()` | end of input; take the results afterwards |
| `candidates()` | ranked list, best first |
| `best()` | top candidate or `None` |
| `reset()` | clear for reuse; language weights survive |
| `weigh_language(lang, w)` | multiply a language's confidences by `w` for ranking |
| `set_default_weight(w)` | weight for unlisted/language-less candidates |

`Candidate` fields: `encoding` (`&'static str`, iconv-compatible
name), `language` (`Option<&'static str>`), `confidence` (`f32` in
`0.0..=1.0`).

## C API

Declared in
[`include/textdetect.h`](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/include/textdetect.h),
built into `libtextdetect`:

```c
#include <textdetect.h>

textdetect_t td = textdetect_new();
textdetect_feed(td, buf, len);       /* per chunk; len 0 is a no-op */
textdetect_finish(td);               /* finalize */

size_t n = textdetect_num_candidates(td);
for (size_t i = 0; i < n; i++) {
    const char *enc  = textdetect_encoding(td, i);   /* "" if none  */
    const char *lang = textdetect_language(td, i);   /* NULL if none */
    float conf        = textdetect_confidence(td, i);
}

textdetect_reset(td);                /* reuse */
textdetect_free(td);
```

The rules that matter:

- **Strings** returned by the getters are owned by the detector and
  valid until the next mutating call (`feed` with `len > 0`,
  `finish`, `reset`, weighting) or `textdetect_free`. Copy them if
  you need them longer.
- **NULL safety**: `NULL` handle → no-op/empty results; `NULL` data
  with `len > 0` → `textdetect_feed` returns non-zero.
- **Threading**: distinct handles are independent and thread-safe;
  one handle must not be shared concurrently.
- OOM terminates the process (no `NULL` returns to check).

Full symbol reference, ownership details and the verified
divergences: [docs/compatibility.md](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/docs/compatibility.md).

## Compatibility interface

Applications that already use
[uchardet](https://gitlab.freedesktop.org/uchardet/uchardet) keep
working without changes:

```c
#include <uchardet.h>            /* TextDetect's install provides this */

uchardet_t ud = uchardet_new();
uchardet_handle_data(ud, buf, len);
uchardet_data_end(ud);
const char *cs = uchardet_get_encoding(ud, 0);
uchardet_delete(ud);
```

- `libtextdetect` itself exports the twelve `uchardet_*` symbols, so
  linking `-ltextdetect` is enough for uchardet source compatibility.
- A separate drop-in `libuchardet` (soname `libuchardet.so.0`,
  `uchardet.dll`) is also installed for binary drop-in use, with the
  upstream header kept verbatim.
- CMake target `TextDetect::uchardet`, pkg-config name `uchardet`.

Where the reference's behaviour is defined, results are bit-exact
with it — verified byte-for-byte at the ABI level over a 158-file
corpus, adversarial inputs and ~120 chunking/lifecycle schedules per
input. Details and method: [docs/compatibility.md](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/docs/compatibility.md).
