# ptvencoder 2.2.7-pre1

**Pre-release on the 2.2 line.** 2.2.7-pre1 = 2.2.6 + a regulator refill no longer drains the output buffer (T-567).
Source: `adaptive-2.2` @ `f8afd5449b` (tag `ptv-2.2.7-pre1`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in
order; `0002`–`0008` are byte-identical to 2.2.6; `0001` differs from 2.2.6 only in `ptvencoder_regulate.c` (one clip
bound + comments), the version define and the changelog. **Moves `dev` only; `stable` stays 2.2.6.** Rollback = 2.2.6.

**What changes (vs 2.2.6)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-567:** after a source hole on a `-regulate` input, the regulator rebuilt its hold at 2 % slower, but the output
  occupancy servo (WUCR) can slow at most 1.5 %. The 0.5 % gap emptied the 1 s frame queue: a repeated picture every ~7 s
  for the rest of the refill (5–15 min) plus a false `[PTV-SELFHEAL] frame_q starved` re-prime (+20–50 repeats). Seen on
  glo Otaku / Unique_TV / EPIC_MUSIC / REDE_GOSPEL (`-regulate` 8–11), same on 2.2.5 and 2.2.6; invisible on the 0.5 s
  default. The refill is now capped at 1 % (`REG_SV_REFILL` 10000 ppm); draining stays at 2 %. A hole of N s refills in
  ~N × 100 s (was ~N × 50 s).

**Verification (2026-12-08):**
- **Key** `rich2997b-reg10/sync_late_6` (`-regulate 10`, a 6 s pause resumed late): 2.2.6 FAIL (1 SELFHEAL, 30 repeats,
  frame queue down to 1 picture) → PASS 2/2 before the gate and PASS in the gate (0 SELFHEAL, dup 0, lip sync worst
  2.4 ms). In the gate since kit `1fd0a2c`.
- **Full gate** (kit `1fd0a2c`, media-v55 `4e9fd1272c9e`, 12 lanes, AC power): 442 runs, 424 PASS, **0 regressions,
  0 INVALID** vs the 2.2.6-pre1 gate baseline. Not PASS: 2 KNOWN SCTE-35 lead-outage FAILs with the same cue as the
  reference (`rich25b sync_flapping` cue 80 −1920 ms vs −1880; `rich2997long-settle sync_burst_once_6` cue 20 −5572 vs
  −5506); 2 "no reference" (the new T-567 key = PASS; `vt-t562 bursty` = its capture is in media-v56 only); 2 PASS runs
  with changed numbers (`mv-t540 starve` worst +18.4 ms, 0 of 16 beyond ±25; `prod-t517 lv_walk400_pause` 0 of 117).
  Results: `tests/results/gate-227pre1cand1/`.
- **T-562 key** (glo-8 Unique_TV capture, `-regulate 8`, media-v56): PASS (no lock, 0 SELFHEAL, dup 0 over 715 s);
  2.2.6-pre1's 11 regulated keys PASS unchanged (`tests/results/keys-t567a/`).
- **Upstream build:** strict `git apply` of all eight + `make ptvencoder` on upstream master `2b5f17425f` (2026-12-08):
  `2.2.7-pre1  FFmpeg N-129650-g2b5f17425f` (binary tests/media/bin/ptv-2.2.7-pre1cand1).

**Watch in the soak:** the channels with large `SV_REGULATE` after a source hole: no `[PTV-SELFHEAL] frame_q starved`,
no repeat runs (`dup=` flat) while `[PTV-REG]` refills; refills take about twice as long as on 2.2.6.

**Rollback:** 2.2.6.
