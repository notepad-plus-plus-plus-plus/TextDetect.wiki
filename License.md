# License

The short version:

- **TextDetect's own code** — the engine, the FFI layer, the CLI,
  the build system, the examples, the documentation — is dual
  **MIT OR Apache-2.0**, your choice.
- **A small set of files originates from third parties** and carries
  its own license; the obligations are narrow and apply only to
  those files.

## What applies to what

| Material | License |
| --- | --- |
| Original TextDetect code (almost everything) | MIT OR Apache-2.0 |
| Detection data tables (`crates/textdetect/src/data/**`) | MPL-1.1 |
| The verbatim `uchardet.h` compatibility header | Mozilla tri-license (notice preserved in the file) |
| Test corpus (`crates/textdetect/tests/corpus/**`) | MPL-1.1 |

The license texts are in the repository root:
[LICENSE-MIT](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/LICENSE-MIT),
[LICENSE-APACHE](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/LICENSE-APACHE),
[LICENSE-MPL-1.1](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/LICENSE-MPL-1.1).

The full record — where each third-party file comes from, why the
MPL applies to it, and what binary redistributors must include — is
[THIRD-PARTY-NOTICES.md](https://github.com/notepad-plus-plus-plus-plus/TextDetect/blob/develop/THIRD-PARTY-NOTICES.md).

## Why the data tables are MPL

The numeric detection tables (language models, frequency tables,
state machines) are ports of tables from the uchardet project, which
inherited them from the Mozilla Universal Charset Detector. Those
tables are distributed under the Mozilla tri-license; TextDetect
elects the MPL 1.1 branch. MPL 1.1 §3.7 explicitly allows the rest
of the project to remain MIT OR Apache-2.0.

These tables are data, not program logic — the engine that uses them
is original Rust code.

## If you distribute binaries

The prebuilt libraries compile the MPL-covered tables into the
binary. When you redistribute those binaries you must, for that
content: include the MPL 1.1 text, the Mozilla/uchardet attribution
notice, and make the corresponding source available. The CMake
install ships the license texts in `share/licenses/textdetect/` so
this is mostly a matter of copying files along.
