# 0008: Support CPython 3.15, Drop Python 3.9, And Build Portable Wheels

## Status

Accepted. Extends [ADR 0004](./0004-python-314-and-free-threading.md).

## Context

Python 3.15.0 introduced official support for standard `3.15` and
free-threaded `3.15t` interpreters, while Python 3.9 reached End of Life in
October 2025. At the same time, building Linux release wheels directly on
`ubuntu-24.04` without a `manylinux` container risks tying wheels to glibc 2.39,
and PyPI lacked a source distribution (`sdist`), Linux `aarch64` wheels, and
macOS `x86_64` wheels.

## Decision

- Drop Python 3.9 and set `requires-python = ">=3.10"`.
- Upgrade `evt3-python` to `pyo3 = "0.30.1"` and `numpy = "0.30"`, raising the
  Python bindings MSRV to Rust 1.85.
- Test CPython 3.10 through 3.15 across Linux, macOS, and Windows in CI,
  including free-threaded `3.14t` and `3.15t` concurrency tests and Linux
  `--no-default-features` verification.
- Switch release wheel and sdist builds to `PyO3/maturin-action@v1` invoked
  from the workspace root with `-m evt3-python/Cargo.toml` so workspace path
  dependencies remain visible inside `manylinux_2_28` containers:
  - Linux `x86_64` and `aarch64` (`manylinux: 2_28`)
  - macOS `aarch64-apple-darwin` and `x86_64-apple-darwin`
  - Windows `x86_64-pc-windows-msvc`
  - Source distribution (`sdist`) published to PyPI and attached to GitHub Releases

## Consequences

- CPython 3.10–3.15 and free-threaded `3.14t`/`3.15t` receive prebuilt wheels.
- Linux wheels run across distributions compatible with `manylinux_2_28` rather
  than requiring glibc 2.39.
- Source builds of `evt3-python` require Rust 1.85 or newer; `evt3` and
  `evt3-cli` keep their Rust edition 2021 compatibility.
