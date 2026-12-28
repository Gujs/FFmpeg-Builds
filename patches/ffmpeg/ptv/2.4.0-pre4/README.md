# ptvencoder 2.4.0-pre4

**= 2.4.0-pre3 + the audio frame sync ON BY DEFAULT + four fixes: T-655, T-674, T-690, T-682.**
Source: `adaptive-2.4` @ `cc44c24ede` (tag `ptv-2.4.0-pre4`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.0-pre3. Moves `dev`; `stable` stays 2.3.0. Rollback = 2.4.0-pre3
(with `PTV_AFS=1` as before) or 2.3.0.

**What changes (vs 2.4.0-pre3)**, full text in `fftools/ptvencoder-changelog.md` (section 2.4.0-pre4):
- **The audio frame sync (T-643) is the default.** A channel no longer needs `PTV_AFS=1`; `PTV_AFS=0` brings the classic (2.3) sound
  path back.
- **T-655:** 170-250 ms of sound sent twice is no longer taken for a relabel (the sound stayed late by that much for good, with
  `lipsync=` at 0). The waveform is compared too, not only the loudness. Audio frame sync only.
- **T-674, T-690:** `lipsync=` on a single input no longer shows a change of the program delay that is not on air (up to +680 ms on a
  source slower than real time). Log only, audio frame sync only.
- **T-682:** a cushion shrink that runs dry within 1 h is the last one until a restart (20-60 repeated pictures every 6 h on bursty
  sources). Both sound paths.

**Verification:**
- Full gate with `PTV_AFS=1` (12 lanes, kit `a0e33ab`, media-v63 `cef1f16effea`): 552 tests, 551 PASS, 0 INVALID, 1 FAIL explained
  (tests/results/gate-240pre4; the published source, built on upstream `9acd48901c`). `vt-t479/sync_gap_3` failed on one 0.41 s pause
  in the output; three other tests, each with its own encoder, paused 0.33-0.42 s in the same second (23:09:37), so it was the test
  machine (cause not found). Repeated three times: 3 PASS, longest pause 0.05 s. The gate was interrupted at 23:10 by a restart of
  the program that ran it and resumed; the 12 interrupted tests ran again from the start.
- On the build of this set (upstream `a2d9195ddd`, tests/results/pre4-tip): 67 tests with `PTV_AFS=0`, all PASS; 17 with
  `PTV_AFS=1`, all PASS. Started without the variable the audio frame sync is on.
- Upstream: strict `git apply` of all eight on upstream master `a2d9195ddd` (2026-12-28); `make ptvencoder`: `2.4.0-pre4  FFmpeg
  N-131002-ga2d9195ddd`. The 11 upstream commits since the gate's build were read; none reaches us (the two in avfilter concern
  `avfilter_graph_request_oldest()`, which ptvencoder does not call, and sinks like `nullsink`).
- Code review: Codex, four rounds, the last one safe to ship. Docs audit (`docaudit.py`): VERDICT PASS.
- Published before the 24 h soak check of 2.4.0-pre3 (due 2026-12-28 18:17 CET).

**Not tested:** NVENC/CUDA (the gate runs on VideoToolbox).

**Known, open:** a pure steady tone gives no evidence whether sound was sent twice (T-655); `lipsync=--` can stay until the source
reopens although the output is in sync (T-668, status only); the backlog of 2.4.0-pre3.
