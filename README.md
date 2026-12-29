# tesseract-plumbing

[![crates.io](https://img.shields.io/crates/v/tesseract-plumbing.svg)](https://crates.io/crates/tesseract-plumbing)
[![docs.rs](https://docs.rs/tesseract-plumbing/badge.svg)](https://docs.rs/tesseract-plumbing)
[![CI](https://github.com/ccouzens/tesseract-plumbing/actions/workflows/rust.yml/badge.svg)](https://github.com/ccouzens/tesseract-plumbing/actions/workflows/rust.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Safe, minimal Rust wrapper around [`tesseract-sys`](https://crates.io/crates/tesseract-sys).

Designed to expose the [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) C API safely with a small, auditable `unsafe` surface, sharing Leptonica types via [`leptonica-plumbing`](https://crates.io/crates/leptonica-plumbing). Adding opinionated abstractions is an explicit non-goal—that is left to higher-level libraries built on top of `tesseract-plumbing` (such as [`leptess`](https://crates.io/crates/leptess) and [`tesseract-rs`](https://crates.io/crates/tesseract)).

## Ecosystem

```
leptonica-sys ──┬──► leptonica-plumbing
                │              │
                └──► tesseract-sys ──► tesseract-plumbing
```

- **Wrapped API:** `TessBaseApi` (init, image/rectangle/resolution/variable/PSM/OEM configuration, recognition, UTF-8/hOCR/ALTO/TSV/LSTM box/WordStr box text, component images, word confidences), `Text`, and `version()`
- **Re-exports:** `leptonica_plumbing`, `leptonica_sys`, and `tesseract_sys`
- **Rust edition:** 2024 (MSRV `1.88`)
- **CI:** Tested on Ubuntu (`x86_64` and `arm64`), Arch Linux, macOS (`arm64`), Windows (`x64` `vcpkg` dynamic and static), and FreeBSD 14, with Valgrind leak checks on `ubuntu-x86_64`

## Usage

```toml
[dependencies]
tesseract-plumbing = "0.16"
```

```rust
use tesseract_plumbing::leptonica_plumbing::Pix;
use tesseract_plumbing::TessBaseApi;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut tess = TessBaseApi::create();
    tess.init_2(None, Some(c"eng"))?;
    let pix = Pix::read(c"image.png")?;
    tess.set_image_2(&pix);
    tess.recognize()?;
    let text = tess.get_utf8_text()?;
    println!("{}", text.as_ref().to_str()?.trim());
    Ok(())
}
```

## Requirements / Features

- **Tesseract:** Requires version `5.2.0` or newer by default. Use `--no-default-features` if building against an older Tesseract (4.1.0+).
- **System libraries:** Links against your system Tesseract and Leptonica via `tesseract-sys` (`pkg-config` on Unix or `vcpkg` on Windows; no build-time downloads). See the [`tesseract-sys` README](https://github.com/ccouzens/tesseract-sys#building) for platform-specific install instructions.
- **Note on C++ exceptions:** `tesseract-plumbing` calls Tesseract's C API directly without a C++ exception-catching shim (tracked upstream in [tesseract-ocr/tesseract#4860](https://github.com/tesseract-ocr/tesseract/issues/4860)).

## Motivation

I'm a maintainer of both [`leptess`](https://crates.io/crates/leptess) and [`tesseract-rs`](https://crates.io/crates/tesseract). There was a lot of duplication in how they interacted with `leptonica-sys` and `tesseract-sys`, and having multiple abstraction layers made it hard to reason about memory safety. Keeping a simple, thin safety layer improves correctness and maintainability for both crates.

## Testing

To test for memory leaks, run the test suite under `valgrind` using Cargo's runner environment variable (also run automatically on `ubuntu-x86_64` in CI):

```bash
CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER="valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=definite,indirect --error-exitcode=1" cargo test --release --lib
```
