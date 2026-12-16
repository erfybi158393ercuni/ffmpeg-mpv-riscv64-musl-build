# ffmpeg + mpv · RISC-V 64 · musl static build

Fully static, CPU-only FFmpeg and mpv binaries for riscv64 Linux,
built with Zig's musl cross toolchain. No ELF interpreter, no
`NEEDED` entries, no dynamic linker involved.

- **Target:** `riscv64-linux-musl`
- **CPU features:** `generic_rv64+i+m+a+f+d+c` (rv64gc — no vector extension compiled in)
- **Toolchain:** Zig cc (cross-compiled on an x86_64 host)
- **Linking:** fully static, libc included
- **Hardware acceleration:** none compiled in. No VAAPI, Vulkan, NVENC,
  QSV, VDPAU or VideoToolbox. No `*_vaapi` encoders, no `-hwaccel`
  support, no libva dependency. Decode and encode are 100% CPU.

This build trades peak performance for portability: it starts on any
riscv64 Linux kernel that can exec an ELF binary, regardless of the
target's libc or installed library versions.

## Why static musl

A static binary removes the entire dynamic-linking failure surface:
no `PT_INTERP` path to resolve, no `GLIBC_xxx` version mismatch, no
relocation or `IFUNC` breakage at startup. On riscv64 — where glibc's
backend and `ld.so` are less battle-tested than on x86/ARM — this
matters more than usual.

## Source layout

Libraries are grouped by licensing / patent considerations, not by
function:

| Layer | Purpose |
|-------|---------|
| `basic` | Permissively licensed codecs, image, container, display libraries |
| `lgpl-obligation` | LGPLv3 components — relinkable sources provided |
| `safe-patent-plus` | TLS stack with post-quantum key exchange |
| `special` | Components requiring an explicit license-route choice |

## Bundled libraries

| Library | Version | License | Layer | Purpose |
|---------|---------|---------|-------|---------|
| libaom | 3.15.3 | BSD-2-Clause | basic | AV1 encode/decode |
| SVT-AV1 | 4.3.0 | BSD-2-Clause + AOM-Patent | basic | AV1 encoder |
| dav1d | 1.5.4 | BSD-2-Clause | basic | AV1 decoder |
| libvpx | 1.17.0 | BSD-3-Clause | basic | VP8/VP9 |
| openapv | 1.1.3.0 | BSD-3-Clause | basic | APV codec |
| opus | 1.6.1 | BSD-3-Clause | basic | Opus audio |
| speex | 1.2.1 | BSD-3-Clause | basic | Speex audio |
| zlib | 1.4 | Zlib | basic | Compression |
| libjxl | 0.12.0 | BSD-3-Clause | basic | JPEG XL |
| libunibreak | 8.0.1 | Zlib | basic | Line breaking |
| harfbuzz | 15.2.0 | MIT | basic | Text shaping |
| libdisplay-info | 0.4.0 | MIT | basic | EDID / display info |
| libdrm | 2.4.134 | MIT | basic | DRM/KMS device enumeration |
| vmaf | 3.2.1 | BSD-2-Clause | basic | Perceptual quality metric |
| lua | 5.2.4 | MIT | basic | Scripting (mpv) |
| alsa-lib | 1.2.16.1 | LGPL-2.1+ | lgpl-obligation | ALSA audio output |
| codec2 | 1.2.0 | LGPL-2.1+ | lgpl-obligation | Low-bitrate speech codec |
| fribidi | 1.0.18 | LGPL-2.1+ | lgpl-obligation | Bidirectional text |
| libass | 0.17.5 | ISC | lgpl-obligation | Subtitle rendering |
| libplacebo | 7.387.0 | LGPL-2.1+ | lgpl-obligation | GPU/shader video pipeline |
| openssl | 3.5.10 | Apache-2.0 | safe-patent-plus | TLS 1.3, X25519MLKEM768 |
| freetype | 2.15.0 | FTL (FTL route, not GPL-2.0) | special | Font rasterization |

> **lua** is pinned to 5.2.4 because mpv's scripting interface targets
> the Lua 5.1/5.2 API and does not accept 5.3+. The Lua 5.5.1 sources in
> this repo are unused exploration artifacts.
>
> **libaom** 3.15.3 is the linked version; 3.15.2 in the tree is a
> retained fallback, not linked.
>
> License identifiers are SPDX-style shorthand. Actual terms live in
> each archive's own LICENSE / COPYING file. Where an upstream
> signature is available (`.sig` / `.asc`), archives here are verified
> against it.

## Performance notes

This build contains **no RISC-V Vector (RVV) code**. Every codec runs
its scalar C path. Concretely:

- dav1d, libvpx and SVT-AV1 ship hand-written RVV assembly guarded by
  compile-time flags. With `-mcpu` lacking `+v`, none of it is emitted —
  the resulting binaries are roughly 2–5× slower on AV1/VP9 workloads
  than an `rv64gcv` build would be.
- H.264 decoding through FFmpeg's internal decoder likewise falls back
  to scalar code.

If you need throughput rather than guaranteed startup, wait for the
`rv64gcv` variant.

## LGPL obligations

Components under `lgpl-obligation` are statically linked into the
final binaries. Per LGPLv3, recipients must be able to relink with
modified versions of those components. Source archives for every LGPL
component are included here, and a complete corresponding source
bundle ships alongside each release — this satisfies the relinking
requirement.

No GPL-only components (x264, x265, etc.) are linked. FFmpeg is built
without `--enable-gpl`.

## FreeType — FTL route

FreeType 2 ships under two mutually exclusive licenses: the FreeType
License (FTL) and GPLv2. This build **explicitly selects the FTL
route** and does not rely on the GPLv2 option, keeping the combined
work free of GPLv2 obligations.

Per FTL, binary redistribution must carry this notice:

> Portions of this software are copyright © 2023 The FreeType Project
> (www.freetype.org). All rights reserved.

## Reproducibility

- `Toolchain.txt` — Zig version, target triple, `-mcpu` feature string
- `ERRATA.txt` — known issues, build caveats, version discrepancies
- `*.sha256` / `*.sig` / `*.asc` — checksums and upstream signatures
- `cross-files/` — meson/cmake cross snippets per library

## Known limitations

- **No RVV.** This build is `rv64gc` (`i+m+a+f+d+c`) only. Vectorized
  paths in dav1d / libvpx / SVT-AV1 are not compiled in. An `rv64gcv`
  build is planned but not shipped here.
- **No hardware acceleration.** FFmpeg is configured with hwaccels
  disabled. There is no `h264_vaapi` / `hevc_vaapi` encoder, no
  `-hwaccel vaapi` decode path, and no libva linkage. `libdrm` is
  present solely for DRM/KMS device enumeration and display info; it
  does not provide any hardware codec path.
- AV1 decoding is software-only (dav1d); real-time high-bitrate AV1
  may be out of reach on low-end riscv64 hardware.
- libvmaf loads its model JSON at runtime via `fopen` (no `dlopen`);
  model files are not bundled and must be supplied separately.

## Similar projects

- [start-the-fire/ffmpeg-musl-forge](https://github.com/start-the-fire/ffmpeg-musl-forge)
  — static musl FFmpeg for amd64/arm64 containers. Same static-musl
  philosophy, but it links GPL components (x264/x265) via
  `--enable-gpl`; this build is deliberately GPL-free. Different
  toolchain (Docker + musl-gcc vs. Zig cc) and architecture
  (amd64/arm64 vs. riscv64).

## License of this repository vs. the binaries

Scripts and documentation in this repository are licensed separately
from the artifacts they produce. That repository license does **not**
relicense the built binaries or any statically linked dependency —
those remain under their respective upstream terms. See the License
column above, the LGPL and FreeType sections, and each source
archive's own LICENSE / COPYING file for the authoritative text.
