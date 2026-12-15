# Python Version Support And Wheel Builds

## Summary

The Python package targets CPython 3.10 through 3.15. This includes both the
standard and free-threaded CPython 3.14 and 3.15 interpreters. The release
workflow builds portable wheels (`manylinux_2_28` for Linux `x86_64` and
`aarch64`, macOS Apple Silicon and Intel, and Windows `x64`) alongside a source
distribution (`sdist`).

## User Impact

- `pip install evt3` has published wheel coverage for CPython 3.10, 3.11,
  3.12, 3.13, 3.14, and 3.15.
- Free-threaded CPython 3.14 (`cp314t`) and 3.15 (`cp315t`) publish
  dedicated wheels. Importing `evt3` keeps the GIL disabled.
- Python 3.9 (EOL October 2025) is no longer supported; package metadata now
  requires Python 3.10+.
- Linux wheels target `manylinux_2_28` on both `x86_64` and `aarch64`, and PyPI
  also receives a source distribution (`sdist`).
- Local source builds continue to use `maturin develop` / `maturin build` and
  require Rust 1.85 or newer.
- HDF5 support remains source-only because it depends on the optional native
  HDF5 toolchain and runtime plugin setup.

## Free-Threading Behavior

- Independent decoder instances can run concurrently.
- Decoded event arrays can be shared between threads for read-only access.
- Concurrent writes to shared NumPy arrays require caller-provided
  synchronization.
- A stateful `Decoder`, `FileDecoder`, or `FileDecoderWithTriggers` instance
  must not be advanced concurrently from several threads.

## Implementation Notes

- `evt3-python/Cargo.toml` uses `pyo3 = 0.30.1` and `numpy = 0.30`.
- The extension declares `gil_used = false`, and decoding entry points
  (`decode_file`, `decode_file_with_triggers`, `decode_bytes`, `Decoder.feed`,
  and file batch iterators) release the GIL via `Python::detach`.
- `.github/workflows/ci.yml` runs the Python synthetic test suite on Python 3.10
  through 3.15 across Linux, macOS, and Windows, checks the Rust 1.85 minimum,
  tests `--no-default-features` on Linux, and runs dedicated concurrency checks
  on Python 3.14t and 3.15t.
- `.github/workflows/release.yml` uses `PyO3/maturin-action@v1` from the
  workspace root (`-m evt3-python/Cargo.toml`) to build `manylinux_2_28`
  wheels (`x86_64` and `aarch64`), macOS (`aarch64-apple-darwin` and
  `x86_64-apple-darwin`), Windows (`x86_64-pc-windows-msvc`), and an `sdist`.

## Verification

- `cargo check -p evt3-python`
- `cargo clippy --all-targets -p evt3-python -- -D warnings`
- `cargo fmt --all`
- `pytest tests/ -v -k "not TestDecodeFile"` on each supported interpreter
- Dedicated free-threaded import and parallel decoding tests on CPython 3.14t and 3.15t
