# ptvencoder 2.4.2-pre1

**= 2.4.1-pre2 with better pictures at the same bitrate (T-714).**
Source: `adaptive-2.4.2` @ `0de1683c5d` (tag `ptv-2.4.2-pre1`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.1-pre2. Moves `dev`; `stable` stays 2.4.0. Rollback = 2.4.1-pre2 or 2.4.0.

**What changes (vs 2.4.1-pre2):**
- **T-714** NVENC is told the real GOP length again. Since 2.2.0 it was told "endless" (ptvencoder places the key frames itself, on the
  same pictures in every rung) and gave B frames too many bits, key frames and P frames too few. The key frames stay where they were.
- A key frame picture dropped before one encoder: the next picture becomes the key frame (was: none for another 2 s).
- **T-720** The start warning about a later output's caption options comes only when they differ from the first output's.

**Verification:**
- **NVIDIA A16** (cow-2, 2026-12-30, ffmpeg with the same GOP settings, 720p 3.8 Mb/s, PSNR): two single clips 46.42 -> 47.14 and 46.90 -> 47.74 dB;
  2x2 mosaic 41.16 -> 44.42 dB, worst picture 35.4 -> 40.0. Equal to an encoder that places a key frame every 60 pictures itself.
- Key frames on the same pictures in every rung: 5 of 5 cases (one rung late, mixed `-g`, a dropped key frame picture).
- 101 related gate keys (single, ladder, mosaic, captions, 25/29.97/50/59.94): 101 PASS, 0 regressions. The full gate was not run.
- Strict `git apply` of all eight + build on macOS and Linux on upstream master `e1d1d39348` (2026-12-30). The upstream commits since
  2.4.1-pre2 were read: one reaches us (a negative PCR is written right in the MPEG-TS writer); 13 keys repeated on `832015d64a`, 13 PASS.
- Code review: Codex, three rounds, no production defect open. Docs audit VERDICT PASS.

**Not tested:** this binary on NVENC/CUDA: the sandbox does that.
**Known, open:** as 2.4.1-pre2; the caption warning can still be wrong for the same value written two ways (log only).
