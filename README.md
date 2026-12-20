# FFmpeg 9.1 + mpv 0.42.0 · RISC-V 64 · musl static build

Fully static, CPU-only FFmpeg 9.1 and mpv 0.42.0 for riscv64 Linux,
cross-built with Zig's musl toolchain. No ELF interpreter, no `NEEDED`
entries, no dynamic linker.

- **Target:** `riscv64-linux-musl`
- **ISA:** `rv64gcv` — RV64GC plus the V extension (RVV 1.0), minimum VLEN 128
- **Linking:** fully static, libc included
- **Licensing:** GPL-free — FFmpeg without `--enable-gpl`, mpv with `-Dgpl=false`
- **Hardware acceleration:** none. No VAAPI, Vulkan, NVENC, QSV, VDPAU,
  VideoToolbox, no libva. Decode and encode are 100% CPU.

## Hardware requirement

These binaries contain unconditional RVV instructions — 269,745 vector
instructions, including 100,866 `vsetvl`. They require a CPU implementing
the V extension and a kernel that enables it. On rv64gc-only hardware the
first vector instruction raises SIGILL; neither the kernel nor the loader
can prevent this.

Static linking removes libc and shared-library dependencies. It does not
remove ISA requirements.

If you need a build for hardware without the V extension, compile from
source with `-march=rv64gc`.

## Testing status

Be aware of what has and has not been exercised:

- **Verified:** the binaries are fully static (`readelf` shows no `INTERP`
  and no `NEEDED`), `mpv --list-protocols` runs to completion under
  `qemu-riscv64`, and the RVV instruction counts above come from
  disassembling the shipped binary.
- **Not verified:** playback on physical RVV hardware. Everything above ran
  under emulation or on the build host. Real-world throughput, audio output
  through ALSA, and DRM/KMS paths have not been tested on a board.
- **Not verified:** long-running stability. Treat the first release as
  something to try, not something to deploy unattended.

If you hit a failure on real hardware, please include `mpv --version`,
`uname -a`, and the contents of `/proc/cpuinfo` in the report.

## libmpv

`libmpv.a` and headers are included. The bundled `mpv.pc` is not usable for
static linking — its `prefix` is an absolute build-machine path and its
`Libs` omits the C++ runtime. Link manually and resolve dependencies
yourself; no integration support is provided.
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

Notes: **lua** is 5.2.4 because mpv targets the Lua 5.1/5.2 API; the 5.5.1
sources in-tree are unused. **libaom** 3.15.3 is linked; 3.15.2 is a retained
fallback, not linked. Identifiers are SPDX shorthand — actual terms live in
each archive's LICENSE/COPYING. Archives with upstream signatures are
verified against them.

## Package layout

    mpv-install/bin/mpv          the player
    mpv-install/lib/libmpv.a     client library
    mpv-install/include/mpv/     headers
    mpv-install/lib/pkgconfig/   mpv.pc (see caveat below)
    license/NOTICE               LGPL §4(a) notice, component list
    license/*-license/           per-component licence texts
    config.txt                   mpv configure summary
    mpv-riscv64-musl.cross.txt   cross file passed to Meson
    mpv-meson-setup.txt          Meson invocation record

The three text files at the root are the recorded build configuration. They
exist so the link step can be reproduced; see "Relinking" under Licensing.

## Licensing

All LGPL components, including FFmpeg and mpv, are offered upstream as
LGPL-2.1-or-later. This distribution elects "or later" and conveys them
under **LGPL-3.0**, so one set of obligations covers the tree.

- **FFmpeg** — no `--enable-gpl`; no x264/x265/xvid, no GPL-only filters.
- **mpv** — `-Dgpl=false` lowers it from GPLv2+ to LGPL-2.1-or-later.
  Without this flag the combined binary would be GPL-2.0-or-later.
- **FreeType** — FTL route, not GPLv2.

Cost: features depending on GPL-only FFmpeg components are absent.

**Relinking (§4(d)(0)).** Both binaries are fully static, so §4(d)(1)
(shared library mechanism) is unavailable and §4(d)(2) (Installation
Information) does not apply to generic binaries. Each release therefore
ships the complete build tree: unmodified sources, the object files and
static archives from the build, and the generated link configuration
(`config.mak` for FFmpeg, `build.ninja` for mpv). Swap the archive member,
re-run the recorded link step. The same material discharges LGPL-2.1 §6,
so a 2.1-only component stays compliant.

Note that some downstream distributions (e.g. Fedora) label certain
LGPL-2.1-or-later sources as 2.1-only in their own metadata; that is a
distributor's conservative choice and does not narrow the "or later"
grant in the upstream sources actually used here.

**Notices.** `COPYING.GPL-3.0` and `COPYING.LGPL-3.0` ship with the sources
(§4(b)); `license/NOTICE` carries the §4(a) prominent-notice text and lists
the components, with per-component licence directories alongside it.
Version output (`mpv-install/bin/mpv --version`) carries the required
LGPL notices.

FreeType FTL requires this notice in binary redistribution:

> Portions of this software are copyright © 1996-2023 The FreeType Project
> (www.freetype.org). All rights reserved.

This repository's own license covers only its scripts and docs. It does
**not** relicense the binaries or any linked dependency.

## Runtime data

Static linking embeds code, not data. None of the following is bundled, and
each one will produce a confusing failure if you forget it:

- **CA certificates** — OpenSSL needs a bundle on disk (e.g.
  `/etc/ssl/certs/ca-certificates.crt`) for HTTPS. Without one, network
  streams fail at TLS setup with a verification error, not a clear
  "no certificates" message.
- **Fonts** — no Fontconfig is linked, so there is no discovery layer and
  no default font. Subtitles and OSD render nothing until you pass
  `--sub-fonts-dir` or `--sub-font` / `--osd-font` pointing at a real file.
- **libvmaf models** — loaded via `fopen`, not `dlopen`. Pass the model path
  explicitly with `model_path=`.

## Using libmpv statically

The release ships `libmpv.a` for `riscv64-linux-musl`. The bundled `mpv.pc`
is not usable for static linking: its `prefix` is an absolute build-machine
path, its `Libs` omits the C++ runtime, and its `Requires:` names a dozen
packages whose `.pc` files do not exist in a musl-static environment. Link
manually.

Tested line for this build — copy verbatim, replace `<prefix>` with the
unpacked install tree:

    zig cc -target riscv64-linux-musl -static \
      -I<prefix>/include your_app.c -o your_app \
      -L<prefix>/lib \
      <PASTE THE -l LIST YOU VERIFIED HERE>

`-lc++ -lc++abi` must remain at the end. Without them the link stops at
`undefined reference to __cxa_*` — mpv's internals are C++ and the archive
carries no runtime.

Verified with a program that calls `mpv_create()` and
`mpv_client_api_version()`; the result is
`ELF 64-bit LSB executable, UCB RISC-V, ..., statically linked`.

If that line does not fit your build, recover the real set from the
recorded link step:

    grep -oE '(-l[a-zA-Z0-9_.+-]+|/[^ ]+\.a)' build.ninja | sort -u

or start with `-lmpv -lc++ -lc++abi` and add whatever the
`undefined reference` messages name. `-lmpv` first, its dependencies after,
the C++ runtime last. Repeat a group if the linker reports a circular
dependency.

Common failures:

| Symptom | Fix |
| --- | --- |
| `undefined reference to __cxa_*` | append `-lc++ -lc++abi` |
| `cannot find -lmpv` | point `-L` at the dir holding `libmpv.a` |
| `undefined reference to pl_*` | add `-lplacebo` |
| `undefined reference to av_*` | add the FFmpeg libraries |
| duplicate symbol errors | repeat the library group |

Your linked binary inherits the RVV requirement described under
"Hardware requirement".

## Known limitations

- **RVV required.** See "Hardware requirement" above.
- **No hardware acceleration.** No `*_vaapi` encoders, no `-hwaccel` path.
  `libdrm` serves DRM/KMS enumeration only.
- **Reduced feature set** from `-Dgpl=false`.
- AV1 decode is software-only; high-bitrate real-time AV1 may be out of
  reach on low-end riscv64 hardware.

## Verify

    readelf -l mpv-install/bin/mpv | grep INTERP   # expect no output
    readelf -d mpv-install/bin/mpv | grep NEEDED   # expect no output

Empty output means no interpreter and no shared-library dependencies.

To confirm the vector extension is actually used:

    llvm-objdump -d --mattr=+v,+zvl128b --no-show-raw-insn mpv-install/bin/mpv \
      | grep -cE '\bvset(i)?vl[i]?\b'

Expect a six-digit count. Note that a plain `objdump` from an x86 host will
report zero — it decodes the wrong architecture and prints `.word` instead
of mnemonics. Use an LLVM build that understands RISC-V, or a native
`riscv64-linux-gnu-objdump`.

## Codec patents

H.264, H.265, AAC, AV1 and VP9 may be patent-encumbered. An open-source
copyright license does not grant every patent authorization for every
jurisdiction or use. Cisco's arrangement for its own OpenH264 binaries does
not extend to a separately built static binary. No patent rights are granted
beyond those in the upstream licenses.

## Similar projects

[start-the-fire/ffmpeg-musl-forge](https://github.com/start-the-fire/ffmpeg-musl-forge)
— static musl FFmpeg/ffprobe plus EBU BMX for amd64/arm64, built natively in
Alpine via Buildx. Same static-musl, CPU-only stance and the same split
between a permissive repo license and differently licensed binaries. Key
differences: it links x264/x265 with `--enable-gpl --enable-version3` and
ships GPL-3.0-or-later; it links Fontconfig; it adds MXF/IMF and H.266/VVC;
it builds natively rather than cross-compiling with Zig.
