# ptvencoder 2.4.0-pre5

**= 2.4.0-pre4 + T-691: the sound follows an ad clip that comes on other PIDs, and is back with the picture.**
Source: `adaptive-2.4` @ `c06672ab29` (tag `ptv-2.4.0-pre5`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.0-pre4. Moves `dev`; `stable` stays 2.3.0. Rollback = 2.4.0-pre4.

**What changes (vs 2.4.0-pre4)**, full text in `fftools/ptvencoder-changelog.md` (section 2.4.0-pre5):
- **T-691** (Western Bound, single input and mosaic, both sound paths, in every version since 2.2.4): an ad clip on other PIDs was
  silent for its whole length, and up to ~12 s after a short one. A real 2-minute clip: 128.9 s silent on air (production 2.2.x and
  pre4 the same), 4.9 s in all with this version.
- A track remembers every PID that fed it, so the programme's sound is taken back with its first packet.

**Verification:**
- `PTV_AFS=1`, 12 lanes, kit `92c2f4f`, media-v63 `cef1f16effea`, built on upstream `a2d9195ddd`: 568 tests, 568 PASS, 0 INVALID, in two
  parts: 273 related tests on candidate 14 (tests/results/sub-240pre5c14), the other 295 on the final source
  (tests/results/gate-240pre5). Candidate 14 differs from the final source only in changelog and log-legend text.
- The recorded 2-minute break replayed on the final source: 2.8 s silent into the clip, 2.1 s out of it, lip sync +0 ms.
- On the build of this set (upstream `d65878e7c9`): the 16 ad-break tests, all PASS (tests/results/tip-240pre5).
- Upstream: strict `git apply` of all eight on upstream master `d65878e7c9` (2026-12-28); `make ptvencoder`: `2.4.0-pre5  FFmpeg
  N-131011-gd65878e7c9`. The 9 upstream commits since the gate's build were read; none reaches us.
- Code review: Codex, 13 rounds. The last one named one case, T-693 (below), judged not a blocker: no channel uses a rule map.
  Docs audit (`docaudit.py`): VERDICT PASS.
- Published before the 24 h soak check of 2.4.0-pre4 (due 2026-12-29 09:57 CET); clean after 3 h on 123 channels.

**Not tested:** NVENC/CUDA (the gate runs on VideoToolbox). No test of their own: some late review fixes for several languages and rule maps.

**Known, open:** sound overlap after a reopen inside a clip (rare, T-692); a rule map together with a copy of the same stream (T-693);
the backlog of 2.4.0-pre4.
