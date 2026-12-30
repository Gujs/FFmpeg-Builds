# ptvencoder 2.4.1-pre1

**= 2.4.0 + a start that needs neither ffprobe nor the source (opt-in) + the same loudness on every channel (always on).**
Source: `adaptive-2.4` @ `22ab328890` (tag `ptv-2.4.1-pre1`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` and `0008` change; `0002`-`0007` are byte-identical to 2.4.0. Moves `dev`; `stable` stays 2.4.0. Rollback = 2.4.0.

**What changes (vs 2.4.0)**, full text in `fftools/ptvencoder-changelog.md` (section 2.4.1-pre1):
- **On every channel, no setting:** loudlive measures the last 20 minutes of audible sound instead of the whole run (T-715). Quiet
  programmes come up, long ad breaks come down to the target, a quiet passage does not bring its noise up. No added delay.
  Known: after an 8 min break with much louder ads (+8 LU) the programme starts ~3 LU low for ~20 s.
- **Only with `-standby` / `-layout_dir`:** bars and silence from the first second, outputs built from what each input carried
  last, one corrective restart (exit 5) when they turn out wrong; mosaics too (T-506, T-554).
- **Only with `-audio_langs`:** `decl=degraded` also when a caption track has had no caption data for 10 min (T-559). Alarm only.
- A mosaic slot can no longer stay on bars after a read timeout inside a reopen (T-708); a mosaic cell may come back with
  subtitles or data missing or added at the end; copies lose nothing at the join of a start on bars (T-703).

**Verification:**
- Full gate, 12 lanes, kit `9582c08`, frame sync on: 595 tests, 595 PASS, 0 INVALID (`tests/results/gate-241c2`, reference
  2.4.1's previous candidate). 572 passed in the first run; it was started without the kit's `PTV_AFS=1`, so 18 tests were left out
  and 5 judged by the classic path's limits. Those 23 ran again with it: 23 PASS (`gate-241c2-afs`). The gate binary differs from
  this source only in the version and one changelog heading.
- On the build of this set (upstream `dad5893701`): 59 tests with damaged or lost source data, 59 PASS (tests/results/tip-241p1).
- Loudness: 16 real channels -23.2 LUFS on average, spread 0.52 LU (before -22.5 / 0.81); approved by listening (owner).
- Upstream: strict `git apply` of all eight on upstream master `dad5893701` (2026-12-30); `make ptvencoder`:
  `2.4.1-pre1  FFmpeg N-131189-gdad5893701`. Upstream changes since 2.4.0 were read: the H.264 decoder now settles its "gray"
  (missing reference) state before it hands a picture on; it matters for damaged video only, hence the tests above.
- Code review: Codex, every change; the last round found one documentation line. Docs audit VERDICT PASS.

**Not tested:** NVENC/CUDA. Needed before the start without a source is used: bars go through CUDA scaling and NVENC first and the
real source joins later. The launcher settings (`SV_STANDBY`, `SV_PROBE=off`, `SV_LAYOUT_DIR`) are in the transcoder branch
`t554-probe-off`, not on `main`.

**Known, open:** T-692, T-693, T-713, T-714, T-716.
