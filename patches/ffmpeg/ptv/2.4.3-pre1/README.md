# ptvencoder 2.4.3-pre1

**= 2.4.2 + the sound stays where it belongs when the source loses sound (T-735) + a mosaic cell comes back with other streams (T-710).**
Source: `adaptive-2.4.3` @ `3c686ad146` (tag `ptv-2.4.3-pre1`, Gujs/FFmpeg). Nine patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0009` are byte-identical to 2.4.2. Moves `dev`; `stable` stays 2.4.2. Rollback = 2.4.2.

**What changes (vs 2.4.2):**
- **T-735** Picture and sound step back together by less than 1 s, the sound by another amount than the picture: the difference was erased on
  the sound at once (since 2.2.1). Where the source had LOST sound there, the sound was early for good with `lipsync=+0ms` (AlrightTV
  2026-12-31: 352 ms). From 60 ms the labels now go out as sent and the sound's place against the pictures decides after about 7 s:
  "was no relabel (sound lost or late)" or "was a relabel, repaired on the stream"; `lipsync=--` until then. In the second case the sound is off by
  that difference for those 7 s. Below 60 ms, and with `PTV_AFS=0`, as before.
- **T-710, T-707** A mosaic cell whose source comes back from an outage with other streams (one more, one less, another order, other PIDs or
  codecs) takes it again; it stayed on bars until a restart.
- **T-730** The sound of a cell no longer stays silent when its source comes back on another clock and changes its sound's format within seconds.
- **T-726** Packets from before an outage are no longer sent ahead of the returned source (held picture and sound back for 10 to 28 s).
- **T-702** One look at a source ends by the clock, also when it sends tables only.

**What comes with FFmpeg master of 2027-01-01** (against 2.4.2's `0b184efe5a`): time stamps for every sound frame of a packet that holds several
(`1e7434c956`); HDR App5 metadata, Matroska, VP9, `v360` and FFmpeg's own tests (not used by our channels).

**Verification:**
- Full gate 604/604 PASS, 0 regressions; 33 standalone results, 72 T-710 cases, 7 T-702 cases, 4 sound-format changes in a mosaic and 9 T-735
  cases all PASS (binary on upstream `9394096ec4`).
- On `758e23f6a5` (after the sound-frame change): 112 gate keys with MP2 / AC-3 sound, damage and format changes: 112 PASS, 0 regressions.
  The commits after it change only FFmpeg's own tests.
- T-735: 2.4.2 leaves the sound 1152 ms (AlrightTV shape) and 277 ms (lost sound) off; this version 0 ms.
- Strict `git apply` of all nine + build on macOS and Linux on upstream master `8283f1cbc9`. docaudit PASS.
- Code review: Codex, five rounds on T-735 (the last without a finding) and nineteen on T-710; three very rare cases accepted (T-737), one (T-731 c).

**Not tested:** this binary on NVENC/CUDA and on real channels: the sandbox does that.
