# magic-mime

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, **`@file:NoGC`** file magic-byte sniffer and anti-spoofing / anti-polyglot upload validator (`0.1.2`, `lin >= 0.22.0-rc.1`). Built for `lin-rails`, `lin-s3`, and any server handling untrusted user uploads.

## Features

- **`DetectFileType(head: Slice[U8]) -> FileType`** (`0 B / 0 allocs`, `--bare` compatible):
  - Images: `PNG`, `JPEG`, `GIF`, `WebP`, `BMP`, `ICO`
  - Documents & Archives: `PDF`, `ZIP`, `OOXML-ZIP` (`.docx`/`.xlsx`/`.pptx`), `GZIP`, `ZSTD`, `LZ4`, `TAR` (`ustar`)
  - Audio / Video: `MP4` (`ftyp`), `FLV`, `WebM` (EBML), `MP3` (ID3 / sync), `WAV`, `FLAC`, `OGG`
  - Binaries & Scripts: `WASM`, `ELF`, `Mach-O`, `PE-EXE` (`MZ`), `SVG`, `HTML`, `XML`, `JSON`, `UTF-8-Text`, `Unknown`
- **`ValidateUpload(filename, declaredMime, head, policy) -> FileType ! MagicError`**:
  - Rejects path-traversal & control-character filenames (`/`, `\`, `..`, NUL, `< 0x20`, `0x7F`, leading/trailing dots or spaces).
  - Detects disguised executables (`MZ`, `\x7FELF`, Mach-O, `\0asm`, `#!`) and active-content/polyglot payloads (`<script`, `<svg`, `<!doctype html`, `<html`, with optional BOM/whitespace) hidden inside non-HTML/XML uploads.
  - Enforces extension ↔ magic match, declared MIME ↔ detected MIME match, and category allowlist policies (`StrictImages`, `SafeMedia`, `SafeDocs`).
- Overflow-safe subtraction bounds (`total - off >= need`) everywhere; zero `unsafe`, zero FFI, zero external deps.

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `--opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Throughput | Memory / Allocs |
| --- | --- | --- | --- | --- | --- |
| `BenchValidateUploadRejectPolyglot` | `266.9 ns` (`182.2 MB/s`) | **`108.7 ns`** | **2.46x** | **`447.4 MB/s`** | `0 B / 0 allocs` |
| `BenchDetectPng` | `34.5 ns` (`801.9 MB/s`) | **`18.7 ns`** | **1.84x** | **`1.45 GB/s`** | `0 B / 0 allocs` |

## Non-Goals

- Does not fully parse container bodies (inspects bounded header slices up to 512–1024 B); pair with dedicated parsers (`image`, `zip`, `pdf`) when deep structural validation is required.
- Does not scan for antivirus/malware signatures inside legitimate archives.

## License

Apache-2.0
