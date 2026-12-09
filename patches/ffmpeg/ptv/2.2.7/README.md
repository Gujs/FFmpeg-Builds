# ptvencoder 2.2.7

**Release (stable) on the 2.2 line — the last planned 2.2 release** (owner 2026-12-08; later 2.2 sets = crash and
production-regression fixes only). 2.2.7 = 2.2.7-pre1 (T-567) + the dead-source log text (T-570).
Source: `adaptive-2.2` @ `696e520324` (tag `ptv-2.2.7`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in
order; `0002`–`0008` are byte-identical to 2.2.7-pre1 (and 2.2.6); `0001` differs from 2.2.7-pre1 only in
`ptvencoder_demux.c` (two log lines), the version define and the changelog. **Moves `dev` and `stable`.** Rollback = 2.2.6.

**What changes (vs 2.2.6)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-567 (from 2.2.7-pre1):** after a source hole on a `-regulate` input the regulator refill is capped at 1 % slow
  (was 2 %, more than the output occupancy servo can absorb): no repeat run and no false `[PTV-SELFHEAL] frame_q starved`
  during the refill on channels with a large `SV_REGULATE`. A hole of N s refills in ~N × 100 s (was ~N × 50 s).
- **T-570:** while a single input is LOST, the first line and each reopen failure said "Immediate exit requested" (reads
  like a shutdown). Now `[PTV-SRC] in0 LOST: no video or sound (...)` and `reopen attempt #N failed (no video within
  30 s)`. Logging only; neither the wrapper nor sync_check matched the old text.

**Verification:**
- **Soak of 2.2.7-pre1** (whole sandbox, 124 channels: live + cow-1/2 + glo-8, 2026-12-08 15:15 → 12-09 17:40 CET,
  ~26 h): 0 crashes, 0 `[PTV-SELFHEAL]`, 0 `[PTV-RUNG]`, 0 clock follows on the video estimate, 0 sync_check restarts;
  the 12 `[PTV-FRAMEQ]` also on the production twins at the same seconds; all 10 restarts = the designed re-probe of a
  reshaped source (exit 4). Every flagged lip-sync reading / repeat explained by its source against the same-source
  production twin and the same channel's earlier days on 2.2.5 / 2.2.6 (two upstream outages hit all sources at once).
  Results: `tests/results/canary-sweep-2.2.7-pre1/` (`soak24-summary.md`).
- **2.2.7-pre1 full gate** (2026-12-08, kit `1fd0a2c`, media-v55): 442 runs, 0 regressions, 0 INVALID vs 2.2.6-pre1;
  no new gate for the T-570 log-text delta (owner 2026-12-08).
- **Release smoke** on the upstream build (kit `feb2e01`, media-v55, vs the 2.2.7-pre1 gate baseline): 5/5 PASS
  (`mv-t540 starve`, `mv-t536 slide`, `mv01 sync_clean`, `vt-t537n sync_hwflip`, T-567 key `rich2997b-reg10
  sync_late_6`; compare22 shows "3 PASS / FAIL changed 1" = the known T-563 ACCEPTANCE-line parse, read by hand);
  T-562 key (media-v56) PASS (no lock, 0 SELFHEAL, dup 0 over 715 s); PINCHECK 12/12 PASS.
  Results: `tests/results/keys-v55-227-up71c7/`.
- **Upstream build:** strict `git apply` of all eight + `make ptvencoder` on upstream master `71c745d4a1` (2026-12-09):
  `2.2.7  FFmpeg N-129769-g71c745d4a1` (binary tests/media/bin/ptv-2.2.7). docaudit VERDICT PASS (2.2.7).

**Rollback:** 2.2.6.
