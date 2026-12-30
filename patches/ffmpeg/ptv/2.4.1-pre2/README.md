# ptvencoder 2.4.1-pre2

**= 2.4.1-pre1 that builds on Linux.** 2.4.1-pre1 does not compile with glibc: do not use it.
Source: `adaptive-2.4` @ `be4806ebd9` (tag `ptv-2.4.1-pre2`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.1-pre1. Moves `dev`; `stable` stays 2.4.0. Rollback = 2.4.0.

**What changes (vs 2.4.1-pre1):** `ptvencoder_layout.c` defines `_GNU_SOURCE`. glibc hides `O_NOFOLLOW` and `O_CLOEXEC` at FFmpeg's
POSIX level; macOS does not, and pre1 was built on macOS only. No other change: what 2.4.1 brings is in the README of 2.4.1-pre1.

**Verification:**
- **Linux build** (Debian 12, gcc 12, glibc 2.36, aarch64, FFmpeg's own flags, NVENC headers on): pre1 fails with exactly the errors
  of the production build and no others; this set compiles, links and runs.
- **On Linux** (x264, CPU): the source layout is saved; a start without the source shows bars from the layout and the source joins;
  outputs that do not fit = one corrective restart (exit 5), the next start is right; a link at the file's place is not followed.
- Strict `git apply` of all eight + `make ptvencoder` on macOS and Linux on upstream master `8249ce40aa` (2026-12-30). The 6 upstream
  commits since pre1 touch only the MOV/MP4 writer, which we do not use.
- The gate (595 of 595) and the 59 damaged-source tests ran on 2.4.1-pre1; the change does nothing on macOS, so they were not repeated.
- Code review: Codex, one low finding, accepted (the helper process closes inherited file handles only up to number 65535).
  Docs audit VERDICT PASS.

**Not tested:** x86_64, the cross compiler of the build box and NVENC/CUDA: the NVIDIA test on the sandbox does that.
**Known, open:** as 2.4.1-pre1.
