# Performance

Method first, numbers second. Every figure below is reproducible from
the committed drivers; nothing is claimed that a CI log cannot show.

## Methodology

- **Identical inputs** for both libraries: same bytes, same chunk
  schedule, same build mode (release), same machine, interleaved
  runs.
- **Two measurement layers**:
  - Rust API: `benches/timings.rs` (dependency-free harness; run with
    `BENCH=1 cargo bench`).
  - C ABI: `c-tests/bench_abi.c` — the *same driver binary* is
    linked twice, once against upstream `libuchardet`, once against
    TextDetect's, so the comparison is the ABI layer, not the
    application.
- Confidence/print paths are excluded from timing loops; buffers are
  pre-faulted. Results are reported as throughput (MB/s) with the
  input size stated, not as isolated micro-scores.
- The C ABI adds per-call work (null validation, `catch_unwind`,
  slice construction): ~1–2 ns/call — measured separately from
  engine throughput so the two are never conflated.

## Results (representative, Linux x86-64 CI-runner class)

### Throughput, whole-buffer detection (2 MB UTF-8 Russian)

| Library | Throughput |
| --- | --- |
| upstream uchardet | 870 MB/s |
| TextDetect C ABI | 866 MB/s (parity) |
| TextDetect Rust API | 1.2–1.5× faster than upstream |

### Corpus wall-clock (158 files, all families)

| Library | Wall time |
| --- | --- |
| upstream uchardet | 1.0 MB/s |
| TextDetect | 1.2 MB/s (faster) |

### Where TextDetect is slower

- Input dominated by the 122-prober single-byte group and GB18030
  state machines: ~8–10% slower than upstream via the CLI path.
- Pathological 1-byte-chunk feeding (2 MB): 190 vs 259 MB/s — the
  ~1–2 ns per-call ABI overhead becomes visible; feeding larger
  chunks removes it entirely.

### Per-operation costs

| Operation | Upstream | TextDetect |
| --- | --- | --- |
| Candidate enumeration | 19 ns/call | 16–18 ns/call |
| Create/feed/destroy cycle | 64 ns | 232 ns |

Create/destroy is ~3.6× slower relatively — 232 ns absolutely, which
is negligible next to any real detection (hundreds of µs). Detector
state is ~1 KiB; memory use is bounded and input-independent.

### No-allocation guarantees (measured)

- 200,000 create/use/destroy cycles including weighting, reset and
  full candidate enumeration: **0 kB RSS growth**.
- No allocation per submitted byte or per getter call.

## Interpretation guide

- Whole-buffer throughput: **parity** (within noise).
- Unicode-dominant workloads: TextDetect tends faster.
- Single-byte-heavy workloads: upstream's C++ is marginally faster;
  the gap is the per-prober Rust state handling.
- The one regime where the ABI overhead shows at all is 1-byte-chunk
  streaming — a pattern real applications should avoid anyway (feed
  what you have; the reference itself documents "the more the
  better").

## Reproducing

```sh
BENCH=1 cargo bench                          # Rust API timings
bash ci/abi-linux.sh                         # full pipeline incl. bench_abi consumers
```

CI runs the same on every push; see the Native ABI workflow logs for
the authoritative per-run numbers.
