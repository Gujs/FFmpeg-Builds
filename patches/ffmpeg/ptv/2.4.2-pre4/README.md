# ptvencoder 2.4.2-pre4

**= 2.4.2-pre3 + the programme's sound after an ad break on other PIDs, without ffprobe (T-725). NINE patches from this version on.**
Source: `adaptive-2.4.2` @ `1887bb5d7e` (tag `ptv-2.4.2-pre4`, Gujs/FFmpeg). Patches for FFmpeg `master`, applied in order.
`0001` carries the change, **`0009-mpegts-pmt-return.patch` is new** (branch `mpegts-pmt-return`, 6 lines in libavformat/mpegts.c);
`0002`-`0008` are byte-identical to 2.4.2-pre3. Moves `dev`; `stable` stays 2.4.0. Rollback = 2.4.0 (2.4.1-pre2 has T-725).

**What changes (vs 2.4.2-pre3):**
- **T-725** An ad break that moves the whole programme to other PIDs could leave a track mapped by rule (`0:a:langs`, `0:a:main`: every start
  without ffprobe) without the programme's sound for hours (cow-1 Western_Bound_Int: 14 of 24 h on 2.4.1-pre2). Two causes, both fixed: FFmpeg's
  TS reader took the programme's unchanged program table for one already read when the PAT returned to it (0009), and the rule bound the clip's
  PID ahead of the take-over that follows picture and sound together (0001).
- **T-725** Tracks mapped by number too: the second of two breaks a few seconds apart, and a clip whose sound starts up to 0.5 s before the
  programme's ends, are followed (~13 s and ~7 s of silence before).
- A PID that feeds a track and changes its codec no longer sends the other codec into that track's decoder (by code reading, no test).

**What comes with FFmpeg master of 2026-12-31:** AC-3 / E-AC-3 decoder fixes (`768f33d54f`, `2859289bd1`, `a838fb300c`).

**Verification:**
- 91 gate results on this binary: 91 PASS, 0 regressions. In them all ad-break shapes (two breaks 15 s and 6 s apart, the clip's table on its own PID,
  another programme number, overlapping sound, single input and mosaic), the declared languages, every AC-3 key and the PMT changes.
- T-725: 2.4.2-pre3 fails 7 of 12 shapes, this binary passes them all; the most sensitive one (two breaks 6 s apart, own table, language rule) three times.
- The first build of this version failed that shape once more (a review fix measured the sound against the picture's previous move): fixed before publishing.
- Strict `git apply` of all nine + build on macOS and Linux on upstream master `a838fb300c`. The full gate was not run: it runs on the last
  2.4.2 candidate before the release.
- Code review: Codex, nine rounds; every finding fixed except the last one, which cannot occur (the re-bind runs only while the last picture packet is < 1 s old).

**Not tested:** this binary on NVENC/CUDA and on the real channel: the sandbox does that (cow-1 Western_Bound_Int, ffprobe off).
**Known, open:** as 2.4.2-pre3.
