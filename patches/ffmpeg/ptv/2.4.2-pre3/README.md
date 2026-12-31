# ptvencoder 2.4.2-pre3

**= 2.4.2-pre2 + a lip sync reading that comes back after an unanswered step (T-668).**
Source: `adaptive-2.4.2` @ `eb97cd3055` (tag `ptv-2.4.2-pre3`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.2-pre2. Moves `dev`; `stable` stays 2.4.0. Rollback = 2.4.2-pre2, 2.4.1-pre2 or 2.4.0.

**What changes (vs 2.4.2-pre2):**
- **T-668** `lipsync=--` stayed until the next reopen when a step of the sound's labels could not be answered (10 h on Get-Fit_TV). Now the
  reading comes back once the sound has been at its place from before the step for 5 minutes in a row (within 40 ms). Status only: no label
  is changed, nothing is repaired. A source whose sound has no steady place from minute to minute keeps `--`.

**What comes with FFmpeg master of 2026-12-30 (any version built on it):**
- `80a550d31f` + `f5a9bf54e8`: the loudness filter needs 76 % less CPU (2.02 -> 0.49 s for 10 minutes of sound on the Mac), the sound is the same (difference
  at most 2.7e-15 in six variants).
- `8d3d6460df`, `4bd80eb7c7`: H.264 decoding of damaged pictures and of mixed interlaced direct prediction.

**Verification:**
- 136 gate keys on this binary: 136 PASS, 0 regressions. In them every key with lost or flipped packets, for the H.264 change. They ran with the
  192 kHz stage of the sound chain in 32-bit float (`:tsf=fltp`), which the launcher does not have yet (T-721).
- T-668: the test key (sound back / relabelled / half way back) and the same in real minutes: PASS; 2.4.2-pre2 fails the key. The function alone on made
  readings: 8 of 8.
- Strict `git apply` of all eight + build on macOS and Linux on upstream master `f5a9bf54e8` (2026-12-30). The full gate was not run.
- Code review: Codex, last round without a finding. Docs audit VERDICT PASS.

**Not tested:** this binary on NVENC/CUDA: the sandbox does that.
**Known, open:** as 2.4.2-pre2.
