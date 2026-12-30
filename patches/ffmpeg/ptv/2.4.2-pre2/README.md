# ptvencoder 2.4.2-pre2

**= 2.4.2-pre1 with far fewer repeated pictures on a source that runs slow (T-713), and no hole in a copied AC-3 track after an outage (T-722).**
Source: `adaptive-2.4.2` @ `fa09401af7` (tag `ptv-2.4.2-pre2`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.2-pre1. Moves `dev`; `stable` stays 2.4.0. Rollback = 2.4.2-pre1, 2.4.1-pre2 or 2.4.0.

**What changes (vs 2.4.2-pre1):**
- **T-713** A source whose time stamps run 1-1.5 % slow (Greater_Love_TV): the output slows earlier and by up to 2 % (was 1.5 %, reached
  only with the picture buffer empty, so it repeated pictures).
- **T-722** A copied AC-3 / E-AC-3 track after an outage: the silence reaches the first real packet, up to about 60 s (was 3 s). At more than
  3 s the track had a hole and the picture was held up to 1.7 s for it. T-713 alone made that happen in 4 of 6 runs of the test.

**Verification:**
- Repeated pictures, old -> new: the recorded Greater_Love_TV source 12 -> 0, at 15 fps 13 -> 0, 1.3 % slow 52 -> 0, 1.6 % slow 23 -> 0, normal source 0 -> 0.
- 195 related gate keys on the T-713 code: 194 PASS; the one failure is T-722. With T-722 that test passes 6 of 6.
- 29 gate keys with a copied sound track (outages, gaps, relabels, start without sound) on this binary: 29 PASS, 0 regressions.
- Strict `git apply` of all eight + build on macOS and Linux on upstream master `9f43c50c0b` (2026-12-30). The two upstream commits since
  2.4.2-pre1 do not reach us (loudnorm on short silent files, a decoder's buffer). The full gate was not run.
- Code review: Codex, no defect in the default configuration. Docs audit VERDICT PASS.

**Not tested:** this binary on NVENC/CUDA: the sandbox does that.
**Known, open:** as 2.4.2-pre1.
