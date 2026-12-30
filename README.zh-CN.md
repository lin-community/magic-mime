# magic-mime

[English](README.md) | 简体中文

纯 Lin 零外部依赖 **`@file:NoGC`** 文件头魔数真实类型嗅探与防伪造/防多态上传校验库（`0.1.2`，`lin >= 0.22.0-rc.1`），面向 `lin-rails`、`lin-s3` 等需要处理不可信用户上传的服务端场景。

## 核心特性

- **`DetectFileType(head: Slice[U8]) -> FileType`**（`0 B / 0 allocs`，兼容 `--bare`）：
  - 覆盖 29 类真实魔数：`PNG` / `JPEG` / `GIF` / `WebP` / `BMP` / `ICO` / `PDF` / `ZIP` / `OOXML-ZIP` / `GZIP` / `ZSTD` / `LZ4` / `TAR` / `MP4` / `FLV` / `WebM` / `MP3` / `WAV` / `FLAC` / `OGG` / `WASM` / `ELF` / `Mach-O` / `PE-EXE` / `SVG` / `HTML` / `XML` / `JSON` / `UTF-8-Text` / `Unknown`。
- **`ValidateUpload(filename, declaredMime, head, policy) -> FileType ! MagicError`**：
  - 严格拦截路径穿越与控制字符文件名（`/`、`\`、`..`、NUL、控制字节、首尾空格或点）。
  - 识别伪装可执行文件（`MZ`/`\x7FELF`/Mach-O/`\0asm`/`#!`）以及带 BOM/前导空白或内嵌于图片头部的 `<script` / `<svg` / `<!DOCTYPE html` / `<html` 多态（Polyglot）攻击载荷。
  - 校验扩展名与真实魔数一致、声明 MIME 与真实 MIME 一致及分类白名单策略（`StrictImages` / `SafeMedia` / `SafeDocs`）。
- 全路径无溢出减法边界（`total - off >= need`），零 `unsafe`、零 FFI、零外部依赖。

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`--opt speed --samples 5 --time 200ms`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 吞吐量 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- | --- |
| `BenchValidateUploadRejectPolyglot` | `266.9 ns`（`182.2 MB/s`） | **`108.7 ns`** | **2.46x** | **`447.4 MB/s`** | `0 B / 0 allocs` |
| `BenchDetectPng` | `34.5 ns`（`801.9 MB/s`） | **`18.7 ns`** | **1.84x** | **`1.45 GB/s`** | `0 B / 0 allocs` |

## 非目标与边界

- 仅检测有限头部切片（建议传入 `>= 512` 字节），不做完整容器深解析或病毒特征库扫描；高危场景请配合 `image`/`zip`/`pdf` 等专用解析器做二次校验。

## 许可协议

Apache-2.0
