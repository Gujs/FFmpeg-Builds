# ptvencoder 2.4.0-pre2

**= 2.4.0-pre1 + T-683: a mosaic slot with late sound is not silent any more.** Changes only `PTV_AFS=1`.
Source: `adaptive-2.4` @ `e9e571a94f` (tag `ptv-2.4.0-pre2`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.0-pre1. Moves `dev`; `stable` stays 2.3.0. Rollback = 2.4.0-pre1,
or without `PTV_AFS=1` (the 2.3 sound path), or 2.3.0.

**What changes (vs 2.4.0-pre1)**, full text in `fftools/ptvencoder-changelog.md` (section 2.4.0-pre2):
- **T-683:** a mosaic slot whose sound comes more than 150 ms behind its pictures was silent for good (sandbox: live Grid_2x1,
  cow-2 GBNews_Euronews and PureFlix). It now loses about 1 s while its lateness is learned, then plays in sync.
- A slot that comes back late with pictures and sound together, and sound labels that went back over what came already, no
  longer make the output wait longer for good.

**Verification:**
- Full gate with `PTV_AFS=1` (12 lanes, kit `b682a18`, media-v63 `cef1f16effea`): 541 tests, 541 PASS, 0 INVALID
  (tests/results/gate-240pre2; binary built on upstream `65a7c554fe`). Run in two parts: a weak power adapter slowed the Mac in the
  first, 8 tests failed there; all 8 passed on good power with the same binary, the 151 passes were kept.
- Code review: Codex, safe to ship.
- Upstream: strict `git apply` of all eight on upstream master `17390c2aaf` (2026-12-26); `make ptvencoder`: `2.4.0-pre2  FFmpeg
  N-130973-g17390c2aaf`. The 17 upstream commits since the gate's build were read, none needs a new test: MOV, MPEG-4, VP9, VVC
  and AV1 only, plus probing of audio without a decoder, a length fix in the x86 sample conversion, rounding on ARM, and the
  merging of unknown channel layouts.
- Docs audit (`docaudit.py`): VERDICT PASS.

**Not tested:** NVENC/CUDA (the gate runs on VideoToolbox).

**Known, open:** a lasting step back of the sound's labels alone can stay unanswered, the sound is off by the step and `lipsync=`
shows `--` (T-686); Fe_TV loses much late sound (T-684); a silent track raises no alarm (T-685); the backlog of 2.4.0-pre1.
