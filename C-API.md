# C API

TextDetect ships two native libraries built from one engine:

| Library | Soname / file | Symbols | Header |
| --- | --- | --- | --- |
| `libtextdetect` (primary) | `libtextdetect.so.0`, `textdetect.dll` | 12 `textdetect_*` + 12 `uchardet_*` | `textdetect.h` |
| `libuchardet` (compatibility) | `libuchardet.so.0`, `uchardet.dll` | exactly the 12 upstream `uchardet_*` | `uchardet.h` (upstream's own file, verbatim) |

There is one detector implementation; the two libraries are thin
wrappers over a shared FFI layer
([`crates/textdetect-ffi`](https://github.com/notepad-plus-plus-plus-plus/TextDetect/tree/develop/crates/textdetect-ffi)).
Pick one per binary — do not link upstream `libuchardet` and
TextDetect's compatibility library together (symbol collision).
Linking `libtextdetect` and `libuchardet` from one install into one
process is possible but pointless (same engine).

## Primary API (`textdetect.h`)

```c
typedef struct textdetect textdetect_t;

textdetect_t  textdetect_new(void);
void          textdetect_free(textdetect_t td);
int           textdetect_feed(textdetect_t td, const void *data, size_t len);
void          textdetect_finish(textdetect_t td);
void          textdetect_reset(textdetect_t td);
size_t        textdetect_num_candidates(const textdetect_t td);
const char   *textdetect_encoding(const textdetect_t td, size_t index);
const char   *textdetect_language(const textdetect_t td, size_t index);
float         textdetect_confidence(const textdetect_t td, size_t index);
void          textdetect_weigh_language(textdetect_t td, const char *language, float weight);
void          textdetect_set_default_weight(textdetect_t td, float weight);
const char   *textdetect_version(void);
```

Minimal use:

```c
textdetect_t td = textdetect_new();
textdetect_feed(td, buf, len);
textdetect_finish(td);
printf("%s %.2f", textdetect_encoding(td, 0), textdetect_confidence(td, 0));
textdetect_free(td);
```

## Compatibility API (`uchardet.h`)

Identical to upstream uchardet's public interface:

```c
uchardet_t ud = uchardet_new();
uchardet_handle_data(ud, buf, len);
uchardet_data_end(ud);
size_t n = uchardet_get_n_candidates(ud);
const char *enc = uchardet_get_encoding(ud, 0);   /* "" when unknown */
const char *lang = uchardet_get_language(ud, 0);  /* NULL when none */
uchardet_delete(ud);
```

`uchardet_get_charset` exists and is deprecated, exactly as upstream.

## Ownership and lifetime rules (both APIs)

- The handle from `*_new` is owned by the caller; exactly one
  `*_free`/`*_delete` must follow. Use after free is undefined
  behaviour (as upstream).
- **Strings returned by the getters are owned by the detector.** They
  remain valid **until the next mutating call** — a feed with positive
  length, `finish`/`data_end`, `reset`, either weighting call — or
  destruction. Copy them (`strcpy` / `std::string`) if you need them
  longer.
- Getters are read-only: repeated queries do not allocate and return
  stable pointers.

## Return values and defined null handling

Upstream uchardet dereferences `NULL` handles — undefined behaviour
there. TextDetect *defines* these cases instead (documented
divergence; well-formed programs observe no difference):

| Call | Result |
| --- | --- |
| `*_free(NULL)` / `*_delete(NULL)` | no-op |
| feed with `len == 0` | returns 0, touches neither handle nor data |
| feed with `NULL` data and `len > 0` | returns 1, state unchanged |
| any getter on a `NULL` handle | `0` / `""` / `NULL` / `0.0` |
| `*_weigh_language(h, NULL, w)` | no-op |
| other failures | OOM terminates the process (as upstream's `new`) |

## Weighting semantics

- `weigh_language(lang, w)`: candidates in that language get
  confidence × `w` for ranking. Activates weighted ranking even when
  the name matches nothing.
- `set_default_weight(w)`: applied to candidates without an explicit
  weight. Alone it never activates weighted ranking.
- Weights survive reset. After reset with weights active, the getters
  keep returning the previously weighed list until new results arrive
  — the reference's observable quirk, made safe (upstream returns
  pointers into freed memory there).

## Threading

Distinct handles are independent and may be used from different
threads simultaneously. A single handle must not be used concurrently
from multiple threads (upstream has the same implicit contract).

## Symbol visibility

Exports are locked by linker version scripts (Linux), exported-symbol
lists (macOS) and `__declspec`-free direct exports (Windows), and
asserted in CI: `libtextdetect` exposes exactly 24 symbols,
`libuchardet` exactly the 12 upstream ones. No Rust types, panics or
layouts cross the boundary; every entry point catches panics
(defense in depth — the engine is fuzz-verified panic-free).

## Verified compatibility

The compatibility library is differentially verified against the
pinned upstream oracle on every push: 383,182 output lines
byte-identical across the 158-file corpus, 33 encoding samples and 41
adversarial inputs at ~120 chunking/weighting/lifecycle schedules
each. See [Testing and Compatibility](Testing-and-Compatibility).

Further reading:
[docs/c-abi.md](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/docs/c-abi.md).
