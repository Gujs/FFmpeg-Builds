# ptvencoder 2.3.0

**Release (stable), the first of the 2.3 line = 2.3.0-pre15, the same running code**: only the version define and the
changelog differ. Source: `adaptive-2.3` @ `d64700939e` (tag `ptv-2.3.0`, Gujs/FFmpeg). Eight patches for FFmpeg `master`,
applied in order; `0002`-`0008` are byte-identical to 2.3.0-pre15. **Moves `dev` and `stable`.** Rollback = 2.2.7 (the
installed package; its patch set needs an upstream checkout older than 2026-12-18, see 2.3.0-pre15).

**What changes (vs 2.2.7)**: full text in `fftools/ptvencoder-changelog.md`:
- one program timeline for a single input: a source event is decided once and applied to every stream; the delay D changes
  in one place and is logged (`[PTV-TL] D a -> b s`)
- frame synchronizer: a late picture is dropped and the picture on air is held; the delay grows only as much as needed. On a
  starved source this shows more repeated pictures than 2.2.7 and adds less delay (measured below)
- sound after a loss, a jump or a source restart is placed by one rule; silence only while there is no sound to play
- declared audio layout (`-audio_langs`); a reopen finds the streams by PID; rate warning `[PTV-RATE]`
- closed captions on FFmpeg newer than 2026-12-16

**Verification:**
- **Soak of 2.3.0-pre15** (sandbox, 123 channels, 24 h, 2026-12-25..26): 0 crashes, 0 core dumps, 1 restart (a source back
  after 300 s with another stream layout: the designed exit 4). Status lines beyond +-25 ms against the same-source
  production twins (2.2.x): cow-1 0.00 / 1.56 %, cow-2 0.00 / 0.52 %, glo-8 0.01 / 0.31 % (EPIC_MUSIC, a dead source, and
  Old_West_TV, on 2.4.0-pre1, left out). `tests/results/canary-sweep-2.3.0-pre15/` (scan2, twins-20261226).
- **Repeats against 2.2.7, explained:** on bursty sources without `-regulate` the cushion shrinks after 6 quiet hours,
  starves and grows again, in both versions. Pursuit_UP, the same source moment (12-25 23:00 CST): 2.3 34 repeats and
  +333 ms delay, 2.2.7 12 repeats and +401 ms.
- **Output measured by content** (8 min each, source + pre15 + 2.2.x production twin recorded together, sound against
  picture relative to the source; `tests/results/rel230-output/`), median: Mysteria -0.4 / twin -33.6 ms, Pursuit_UP +0.7 /
  +103.0, NTD +0.2 / -22.6, TruBLU within 5 ms on both across two source clock jumps, RaceCentral +2.1 / -10.3 (single
  windows up to +35 ms on a source losing packets: the picture's place moves by one frame, T-671). Captions of the first four
  as text: the same finished rows as the twin (984 rows; one differs, a character lost on the twin's side).
- **2.3.0-pre15 gate:** 528 runs, 527 PASS, 1 FAIL = vt-t511/wildtv (known, fixed in 2.4.0); no new full gate for this
  version-only change.
- **On this build** (upstream of today): 65 related keys (captions, jumps, late sound, video switches, production filter graph,
  mosaics) all measured PASS; 54 of them are marked INVALID by the kit because the Mac ran on battery (slower, so a false
  FAIL was possible, a false PASS is not expected) and were not repeated. T-678 caption key 367 of 367 rows; the `0004`
  decoder checks PASS. `tests/results/smoke-230rel/`.
- **Not tested:** NVENC/CUDA with this upstream (the soak ran pre15 on NVENC, built on an earlier upstream).
- **Upstream build:** strict `git apply` of all eight + `make ptvencoder` on upstream master `e14354e603` (2026-12-26):
  `2.3.0  FFmpeg N-130939-ge14354e603`. docaudit VERDICT PASS (2.3.0).

**Known, open:** T-681 (`lipsync=` is a 30 s average: up to ~80 s beyond +-25 ms after a step while the sound is right;
2.2.7 too), T-674 (`lipsync=` wrong on a source below real time), T-679 (a sound offset up to ~35 ms can stand for hours on
a source with constant losses, Old_West_TV; by design in 2.2.x too, 2.4 addresses it), T-511 and T-640 part 2 (2.4.0).
