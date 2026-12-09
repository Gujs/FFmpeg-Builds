# ptvencoder 2.3.0-pre3

**Pre-release on the 2.3 line = 2.3.0-pre2 + the 2.2.6 / 2.2.7 fixes (T-562, T-567, T-570), no new feature — the first
2.3 soak candidate (owner 2026-12-08: soak first, the features one pre later).** Source: `adaptive-2.3` @ `2b37a8569f`
(tag `ptv-2.3.0-pre3`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are
byte-identical to 2.3.0-pre2 (and 2.2.5 … 2.2.7-pre1); `0001` carries the change. **This does NOT move `dev`** (owner
2026-12-04: `dev` stays on the 2.2 line while 2.3 soaks); build it with `PTV=2.3.0-pre3`. `stable` = 2.2.6. Rollback =
2.3.0-pre2, or 2.2.6 / 2.2.7-pre1 (there is no switch back to the old clock inside 2.3).

**What changes (vs 2.3.0-pre2)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-562: a regulated input follows only its PCR clock measure, never the video estimate.** On a bursty source the
  video-arrival estimate read bursts as a fast clock (false locks up to +16 000 ppm that drained the frame queue). No PCR
  measure = no follow. Same code as 2.2.6.
- **T-567: the regulator refills at most 1 % slow** (was 2 %). After a source hole on a `-regulate` input the 2 % refill
  outran the output's occupancy servo (at most 1.5 % slow): the frame queue ran dry, a picture repeated every ~7 s and a
  false `[PTV-SELFHEAL]` re-primed. A hole of N s now refills in ~N × 100 s. Same code as 2.2.7-pre1.
- **T-570: the dead-source lines name the `-lost_after` cut** ("no video or sound" / "reopen attempt #N failed (no video
  within 30 s)") instead of "Immediate exit requested", which read as an abort. Log text only. Same as 2.2.7.

**Verification:**
- Full gate (12 lanes, kit `1fd0a2c`, media-v55 `4e9fd1272c9e`, binary `ptv-2.3.0-pre3cand1` = the same `fftools/` tree
  on upstream `2fd6d21f76`) against the 2.3.0-pre2 gate baseline: 442 runs, 424 PASS, **1 regression explained and
  re-judged, 0 INVALID**:
  - `rich2997long-settle/sync_burst_once_6` "latency GREW 1.44 -> 1.61 s" (baseline 1.74 s): measured = T-567's 1 %
    refill moves the climb back to the fixed delay into the settle window (pre3 3/3 runs, pre2 2/2 PASS, pre3 with only
    the refill cap back at 2 % PASS). It never exceeds the pre-event delay. Owner 2026-12-08: the checker counts growth
    only above the pre-event delay + 0.15 s (T-574, kit `feb2e01`, selftest +2 cases); pre3 on that kit PASS
    (1.50 -> 1.75 s). Evidence `tests/results/settle-230pre3`.
  - `vt-t562/bursty` no reference / INVALID = its capture is in media-v56, not v55; PASS on media-v56 (no lock, 0
    SELFHEAL, dup 0 over 715 s).
  - 2 "FAIL changed" that are PASS with moved numbers (`mv-t540/starve`, `prod-t517/lv_walk400_pause`).
- Upstream build: strict `git apply` of all eight + `make ptvencoder` on upstream master `e2c3105c98` (2026-12-09):
  `2.3.0-pre3  FFmpeg N-129699-ge2c3105c98`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.3.0-pre3).
- Smoke on that binary (`tests/results/keys-v55-230pre3-upe2c3`, kit feb2e01, ref = the pre3 gate): 6 runs, 0
  regressions, 0 INVALID — `mv-t540 starve` (worst +13.9 ms, 0 of 16 beyond ±25), `mv-t536 slide`, `mv01 sync_clean`,
  `vt-t537n sync_hwflip`, T-567 key `rich2997b-reg10 sync_late_6`, `rich2997long-settle sync_burst_once_6` PASS; T-562
  key PASS; pinchk all PASS.
- Docs audit (`docaudit.py`) on the pre3 binary: VERDICT PASS (guide "Applies to" names 2.3.0-pre3; Confluence page
  349634561 republished from it).
- Baselines: `tests/results/baselines/2.3.0-pre3/4e9fd1272c9e/{gate,keys}`.

**Known, open:** the "From 2.2" items re-checked on 2.3 during its soak (T-564, T-565, T-568, T-569, T-572), T-561,
T-543, T-545, T-573.

**Rollout:** soak tier, after 2.2.7 is released: every soak channel on `PTV=2.3.0-pre3` for 24 h against its 2.2.7
production twin. Watch: `[PTV-TL]` D changes, `[PTV-BURSTY]` advice, `[PTV-CLOCK]` follows (all "measured on its PCR"),
`[PTV-SELFHEAL]` (expected 0 on regulated channels), `[PTV-RUNG]` / `[PTV-FRAMEQ]`, sync-check restarts.

**Rollback:** 2.3.0-pre2, or 2.2.6 (`stable`).
