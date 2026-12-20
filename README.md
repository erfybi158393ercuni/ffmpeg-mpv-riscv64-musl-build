# ffmpeg9.1 + mpv0.42.0 · RISC-V 64 · musl static build

Fully static, CPU-only FFmpeg 9.1 and mpv 0.42.0 for riscv64 Linux, cross-built with Zig's musl toolchain. No ELF interpreter, no `NEEDED` entries, no dynamic linker.

- **Target:** `riscv64-linux-musl`
- **CPU:** `generic_rv64+i+m+a+f+d+c+v` (rv64gcv —have vector extension)
- **Linking:** fully static, libc included
- **Licensing:** GPL-free — FFmpeg without `--enable-gpl`, mpv with `-Dgpl=false`
- **Hardware acceleration:** none. No VAAPI, Vulkan, NVENC, QSV, VDPAU, VideoToolbox, no libva. Decode and encode are 100% CPU.

Starts on any riscv64 kernel that can exec an ELF binary, regardless of the host's libc or installed libraries.

## Bundled libraries

| Library | Version | License | Purpose |
|---------|---------|---------|---------|
| libaom | 3.15.3 | BSD-2-Clause + AOM-Patent | AV1 encode/decode |
| SVT-AV1 | 4.3.0 | BSD-2-Clause + AOM-Patent | AV1 encoder |
| dav1d | 1.5.4 | BSD-2-Clause | AV1 decoder |
| libvpx | 1.17.0 | BSD-3-Clause | VP8/VP9 |
| openapv | 1.1.3.0 | BSD-3-Clause | APV codec |
| opus | 1.6.1 | BSD-3-Clause | Opus audio |
| speex | 1.2.1 | BSD-3-Clause | Speex audio |
| zlib | 1.4 | Zlib | Compression |
| libjxl | 0.12.0 | BSD-3-Clause | JPEG XL |
| libunibreak | 8.0.1 | Zlib | Line breaking |
| harfbuzz | 15.2.0 | MIT | Text shaping |
| libass | 0.17.5 | ISC | Subtitle rendering |
| libdisplay-info | 0.4.0 | MIT | EDID / display info |
| libdrm | 2.4.134 | MIT | DRM/KMS enumeration only |
| vmaf | 3.2.1 | BSD-2-Clause-Patent | Perceptual quality metric |
| lua | 5.2.4 | MIT | mpv scripting |
| alsa-lib | 1.2.16.1 | LGPL-2.1+ | ALSA audio output |
| codec2 | 1.2.0 | LGPL-2.1+ | Low-bitrate speech |
| fribidi | 1.0.18 | LGPL-2.1+ | Bidirectional text |
| libplacebo | 7.387.0 | LGPL-2.1+ | Shader video pipeline |
| openssl | 3.5.10 | Apache-2.0 | TLS 1.3, X25519MLKEM768 |
| freetype | 2.15.0 | FTL (not GPL-2.0) | Font rasterization |

Notes: **lua** is 5.2.4 because mpv targets the Lua 5.1/5.2 API; the 5.5.1 sources in-tree are unused. **libaom** 3.15.3 is linked; 3.15.2 is a retained fallback, not linked. Identifiers are SPDX shorthand — actual terms live in each archive's LICENSE/COPYING. Archives with upstream signatures are verified against them.

## Licensing

All LGPL components, including FFmpeg and mpv, are offered upstream as LGPL-2.1-or-later. This distribution elects "or later" and conveys them under **LGPL-3.0**, so one set of obligations covers the tree.

- **FFmpeg** — no `--enable-gpl`; no x264/x265/xvid, no GPL-only filters.
- **mpv** — `-Dgpl=false` lowers it from GPLv2+ to LGPL-2.1-or-later. Without this flag the combined binary would be GPL-2.0-or-later.
- **FreeType** — FTL route, not GPLv2.

Cost: features depending on GPL-only FFmpeg components are absent.

**Relinking (§4(d)(0)).** Both binaries are fully static, so §4(d)(1) (shared library mechanism) is unavailable and §4(d)(2) (Installation Information) does not apply to generic binaries. Each release therefore ships the complete build tree: unmodified sources, the object files and static archives from the build, and the generated link configuration (`config.mak` for FFmpeg, `build.ninja` for mpv). Swap the archive member, re-run the recorded link step. The same material discharges LGPL-2.1 §6, so a 2.1-only component stays compliant.
Note that some downstream distributions (e.g. Fedora) label certain
 LGPL-2.1-or-later sources as 2.1-only in their own metadata; that is a
 distributor's conservative choice and does not narrow the "or later"
 grant in the upstream sources actually used here.

**Notices.** `COPYING.GPL-3.0` and `COPYING.LGPL-3.0` ship with the sources (§4(b)); `NOTICE` carries the §4(a) prominent-notice text and lists the components. Version output ( ffmpeg -version ,  mpv --version ) carries the required LGPL notices.

FreeType FTL requires this notice in binary redistribution:

Portions of this software are copyright © 1996-2023 The FreeType Project (www.freetype.org ). All rights reserved.

This repository's own license covers only its scripts and docs. It does **not** relicense the binaries or any linked dependency.

## Runtime data

Static linking embeds code, not data. None of the following is bundled:

- **CA certificates** — OpenSSL needs a bundle on disk (e.g. `/etc/ssl/certs/ca-certificates.crt`) for HTTPS.
- **Fonts** — no Fontconfig is linked, so there is no discovery layer. Use `--sub-fonts-dir` or `--sub-font` / `--osd-font`.
- **libvmaf models** — loaded via `fopen`, not `dlopen`.

## Known limitations

- **Have RVV.** An `rv64gcv` variant is supported.
- **No hardware acceleration.** No `*_vaapi` encoders, no `-hwaccel` path. `libdrm` serves DRM/KMS enumeration only.
- **Reduced feature set** from `-Dgpl=false`.
- AV1 decode is software-only; high-bitrate real-time AV1 may be out of reach on low-end riscv64 hardware.

## Verify

    readelf -l ffmpeg | grep INTERP   # expect no output
    readelf -d ffmpeg | grep NEEDED   # expect no output

Both empty means no interpreter and no shared-library dependencies.

## Codec patents

H.264, H.265, AAC, AV1 and VP9 may be patent-encumbered. An open-source copyright license does not grant every patent authorization for every jurisdiction or use. Cisco's arrangement for its own OpenH264 binaries does not extend to a separately built static binary. No patent rights are granted beyond those in the upstream licenses.

## Similar projects

[start-the-fire/ffmpeg-musl-forge](https://github.com/start-the-fire/ffmpeg-musl-forge) — static musl FFmpeg/ffprobe plus EBU BMX for amd64/arm64, built natively in Alpine via Buildx. Same static-musl, CPU-only stance and the same split between a permissive repo license and differently licensed binaries. Key differences: it links x264/x265 with `--enable-gpl --enable-version3` and ships GPL-3.0-or-later; it links Fontconfig; it adds MXF/IMF and H.266/VVC; it builds natively rather than cross-compiling with Zig.

# Linking against libmpv (riscv64-linux-musl, static)

This release ships a fully static `libmpv.a` built for
`riscv64-linux-musl` with Zig 0.15.2 (LLVM 21.1.8). The bundled
`mpv.pc` is **not** usable as-is for static linking, so link manually
as shown below.

## Why not pkg-config

`mpv.pc` has two problems for consumers of this static archive:

- `prefix` is an absolute path from the build machine.
- `Libs` does not list the C++ runtime, so a static link fails with
  `undefined reference to __cxa_*` unless you add it yourself.

Its `Requires:` line also pulls in a dozen packages (libass,
libavcodec, …) whose `.pc` files are not present in a musl-static
environment, so `pkg-config --static --libs mpv` will not resolve.
Manual linking is the reliable path.

## Minimal working link

    zig cc -target riscv64-linux-musl -static \
      -I<prefix>/include your_app.c -o your_app \
      -L<prefix>/lib -lmpv -lc++ -lc++abi

`-lc++ -lc++abi` are **required**. Without them you will see:

    undefined reference to `__cxa_allocate_exception'
    undefined reference to `__cxa_throw'
    ...

### Verified

The command above was tested and produces:

    ELF 64-bit LSB executable, UCB RISC-V, RVC, double-float ABI,
    version 1 (SYSV), statically linked

## Link order

If you link additional static libraries, put `-lmpv` before the
FFmpeg / support libraries it depends on, and keep the C++ runtime
last. A typical full sequence:

    -lmpv -lavcodec -lavformat -lavutil -lswscale -lswresample \
    -lass -lfreetype -lfontconfig -lharfbuzz -lz -lbz2 -llzma \
    -ldrm -lpthread -lm -lrt -lc++ -lc++abi

Adjust to the features your build of mpv actually enables.

## C++ consumers

If your application is C++, link with `zig c++` (or set the C++
runtime yourself); the same `-lc++ -lc++abi` requirement applies.

    zig c++ -target riscv64-linux-musl -static \
      -I<prefix>/include your_app.cpp -o your_app \
      -L<prefix>/lib -lmpv -lc++ -lc++abi

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `undefined reference to __cxa_*` | C++ runtime not linked | add `-lc++ -lc++abi` |
| `cannot find -lmpv` | wrong `-L` path | point `-L` at the dir containing `libmpv.a` |
| `undefined reference to mpv_create` | using `-Lmpv` / `-lMPV` | use lowercase `-lmpv` |
| many `undefined reference to av_*` | FFmpeg static libs missing | add the FFmpeg libraries (see Link order) |

## Runtime target

The archive is built with RVV enabled (`Tag_RISCV_arch` includes
`v1p0`, `zvl128b`). The `mpv` binary in this release contains
~270k RVV vector instructions (100k+ `vsetvl`), so the vector unit
is used on hardware that provides it. The binary is static musl and
does not `dlopen` anything.
