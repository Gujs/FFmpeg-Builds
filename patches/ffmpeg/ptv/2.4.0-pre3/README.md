# ptvencoder 2.4.0-pre3

**= 2.4.0-pre2 + five fixes: T-686, T-685 (only `PTV_AFS=1`), T-687, T-681, T-689 (both sound paths).**
Source: `adaptive-2.4` @ `42fde11f9f` (tag `ptv-2.4.0-pre3`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.4.0-pre2. Moves `dev`; `stable` stays 2.3.0. Rollback = 2.4.0-pre2
or 2.3.0.

**What changes (vs 2.4.0-pre2)**, full text in `fftools/ptvencoder-changelog.md` (section 2.4.0-pre3):
- **T-686:** a lasting step back of the sound's labels alone is answered on broadcast sources too, about 7 s after it (it could stay
  unanswered: sound off by the step, or silent).
- **T-685:** a track whose sound all comes too late says so in the log: `[PTV-AFS] aK(inN) SILENT ON AIR`, and when it ends.
- **T-687:** a DVB subtitle or its clear in a mosaic no longer goes out one source picture early. Also on a single input: a copied
  packet with the same time stamp as the one before it goes out one tick later instead of being dropped.
- **T-681, T-689:** `lipsync=` no longer shows a held picture after a gap (up to +433 ms, fading over 80 s) or half a mosaic step
  (-33 ms in one line). Without `PTV_AFS=1` the slow corrector and the step after an audio format change no longer act on the first.

**Verification:**
- Full gate with `PTV_AFS=1` (12 lanes, kit `7c3f21a`, media-v63 `cef1f16effea`): 550 tests, 550 PASS, 0 INVALID
  (tests/results/gate-240pre3; code `c48686c57f`, the published commit adds two changelog lines; built on upstream `17390c2aaf`).
- Without `PTV_AFS=1`: 55 related tests on the final code, all PASS (tests/results/sub-240pre3c4).
- Upstream: strict `git apply` of all eight on upstream master `9acd48901c` (2026-12-27); `make ptvencoder`: `2.4.0-pre3  FFmpeg
  N-130991-g9acd48901c`. The 18 upstream commits since the gate's build were read. Two can reach us, both in the H.264 decoder:
  picture order after lost frames (`564a21cf63`; the 45 loss, corruption and channel-capture tests on `eb8147ea78`: 45 PASS,
  tests/results/sub-240pre3tip) and wider line-size types (`9acd48901c`; 12 of them again on that build: 12 PASS, sub-240pre3tip2).
- Code review: Codex, safe to ship. Docs audit (`docaudit.py`): VERDICT PASS.
- 2.4.0-pre2 on the sandbox, 17 h: 124/124 running, no crash, no self-heal, memory flat. Published before its 24 h check on the
  owner's word.

**Not tested:** NVENC/CUDA (the gate runs on VideoToolbox).

**Known, open:** a status line between a step of the output delay and the sound's step 0.2-0.5 s later shows it once in `lipsync=`
(T-690); the backlog of 2.4.0-pre2.
