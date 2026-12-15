# mpv + FFmpeg static build for riscv64-linux-musl

A self-contained, statically linked mpv build for 64-bit RISC-V Linux
using the musl C library. Built from upstream sources, licensed under
LGPLv3.

## What's inside

- `bin/mpv` — the player, statically linked against FFmpeg and every
  codec library it needs
- `mpv-part/` — mpv source, build tree, build records, licence texts
- `ffmpeg-part/` — FFmpeg source and build tree
- `extensions/` — every third-party library that went into the binary,
  grouped by licence obligation, each with its own `src/`, `install/`
  and `license/`
- `mpv-part/license/NOTICE` — the authoritative licensing statement.
  Read this one first.

## Platform

Target triple: `riscv64-linux-musl`
CPU flags: `rv64imafdc`, generic, no vendor extensions
Compiler: zig cc, no glibc dependency

Runs on any riscv64 Linux whose kernel provides the syscalls mpv uses.
Exercised under QEMU user-mode emulation on an x86_64 host.

## Licensing

The whole binary is conveyed under **LGPLv3**. Why mpv's LGPLv2.1-or-
later was upgraded to match FFmpeg's LGPLv3 is explained in
`mpv-part/license/NOTICE`.

Corresponding source for every linked library ships inside this
archive. You do not have to ask for it.

## Verifying the download

    sha256sum -c ffmpeg+mpv_lgplv3+_linux-musl-static-riscv64-imafdc-test-build.tar.zst.sha256

## Reproducing the build

Cross file, meson setup command, ninja build and install logs, and the
strip invocation are recorded under `mpv-tool/config/` and
`ffmpeg-part/`.

## How this was made

A hobby project by one maintainer, built and documented with
substantial help from an AI assistant (Tencent Yuanbao, DeepSeek model).
The AI contributed to:

- reading upstream licence headers and sorting each library into its
  obligation group
- drafting and revising the NOTICE text
- reviewing shell commands before they ran
- catching concrete errors: broken symlinks, 700/600 permissions that
  would have made shipped source unreadable, and a self-referential
  checksum entry

Every technical claim was checked against the actual build output or
upstream sources before being accepted. The AI compiled nothing, chose
no licences, and holds no copyright in this work. Compliance
responsibility rests with the maintainer alone.

Because an AI-assisted process raises the chance of a subtle mistake
rather than lowering it, corrections are welcome.

## Known limitations

- Software decoding only, no GPU acceleration.
- Generic rv64imafdc target, not tuned for any particular board.
- Verified under QEMU user-mode, not on physical RISC-V hardware.
- A test build, not a distribution-grade release.

- Patent note: see ffmpeg-mpv-riscv64-linux-musl.tar.zst/ffmpeg-part/src/ffmpeg-9.1/README.RISCV64-only-c-build-example.md (或你实际路径) for the
patent disclaimer. Codec patents (H.264/H.265) may require
separate permission for commercial use.

