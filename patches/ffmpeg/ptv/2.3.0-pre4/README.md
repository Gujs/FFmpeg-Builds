# ptvencoder 2.3.0-pre4

**Pre-release on the 2.3 line = 2.3.0-pre3 + frame-sync fixes from the first 2.3 sandbox soak, no new feature.**
Source: `adaptive-2.3` @ `4071c4137c` (tag `ptv-2.3.0-pre4`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in
order. `0002`–`0008` are byte-identical to 2.3.0-pre3; `0001` carries the change. **Moves `dev`** (the 2.3 line is `dev`
since 2026-12-09); `stable` stays 2.2.7. Rollback = 2.3.0-pre3, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre3)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-578: a catch-up cut after the frame queue dropped.** A bank retiring onto a full frame queue left minutes of
  near-frozen picture (glo-8 ACE_TV 832 s, EPIC_MUSIC 596 s). The picture after the drop is now shown at once:
  `[PTV-TL] D a -> b s (catch-up cut: ...)`, a run counted into one line.
- **T-582: re-lock when the source's video time goes back.** A backward video step kept as sent discarded every picture
  until the content caught up (glo-8 TV+M: 2 h and 3.5 h of black after a loss). The clock now re-locks at its fixed
  delay: `[PTV-TL] D a -> b s (re-lock: the source's time went back)`.
- **T-587: that re-lock needs 1 s of pictures in a row more than 1 s behind;** one late straggler is dropped as in pre3
  (found by the pre4 gate: a real AWE capture re-locked on one pre-gap picture and stayed silent 21 s).
- **T-584: a source time before the house origin keeps its content index** (was clamped: frozen picture after a step
  back longer than the channel's uptime; SCTE-35 cues after such a step were dropped).
- **T-586: the sound of the first pictures after a restart is kept.** The newest 2 s of real sound that arrived while
  the source still held are fed when it is back (`[PTV-SRC] ... the source is back: the last N s of its sound from the
  hold (M frames) fed first`).

**Verification:**
- Full gate (12 lanes, kit `49a3d7e`, media-v55 `4e9fd1272c9e`, binary `ptv-2.3.0-pre4cand3` = the same `fftools/` tree
  on upstream `e482e5b420`) against the 2.3.0-pre3 gate baseline: 445 runs, 425 PASS, **0 regressions, 0 INVALID**, fixed
  1 (`rich2997long-settle/sync_burst_once_6`), 3 "FAIL changed" that are PASS with moved numbers, 3 without a reference
  (the new keys). Two earlier candidate gates found T-586 (`vt-vfgap/sync_vfirst_18`) and T-587 (`vt-cap-awe/gap_20`,
  sound back at 43.0 s; pre3 43.9 s, cand1/2 63.7-65.8 s) — both fixed before this gate.
- New keys on media-v57 (`59d08cd30051`): `vt-t562/bursty`, `vt-t578/gap3fast`, `vt-t582/restartlate`,
  `vt-t584/restartlate` all PASS (frozen/black after the return 0 s, 24 pictures dropped before the re-lock).
- Upstream build: strict `git apply` of all eight + `make ptvencoder` on upstream master `67d9405a19` (2026-12-11):
  `2.3.0-pre4  FFmpeg N-129826-g67d9405a19`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.3.0-pre4).
- Smoke on that binary (`tests/results/keys-v55-230pre4-up67d9`, kit 49a3d7e, 4 lanes, ref = the pre4cand3 gate): 8 runs,
  **0 regressions, 0 INVALID** — `vt-vfgap/sync_vfirst_18` (T-586), `vt-cap-awe/gap_20` (T-587), `vt-t578/gap3fast`,
  `mv-t540/starve` (worst +15.4 ms, 0 of 16 beyond ±25), `mv01/sync_clean`, `vt-t537n/sync_hwflip`,
  `rich2997b-reg10/sync_late_6`, `rich2997long-settle/sync_burst_once_6` all PASS.
- Docs audit (`docaudit.py`) on the pre4 binary: VERDICT PASS (guide "Applies to" names 2.3.0-pre4; Confluence page
  349634561 republished from it).

**Known, open:** T-583 (sound after a large program-map jump with the audio labelled ahead of the video; with T-579, next
pre), T-585 (TOLLY_TV: frame queue pinned full for hours after a bank retirement, latency not drained, a "dropping" line
without drops; re-check on the pre4 soak), T-588 (kit: the content judge's live share hides a silence before the first
live window), and the "From 2.2" items re-checked during the 2.3 soak (T-564, T-565, T-568, T-569, T-572).

**Rollout:** soak tier (live + cow-1/2 + glo-8) on `PTV=dev` for 24 h against the 2.2.7 production twins. Watch:
`[PTV-TL]` "re-lock" and "catch-up cut" lines (each should follow a real source event), `[PTV-FRAMEQ]` runs after a
`BANK retired` (expected short now), glo-8 TV+M / ACE_TV / TOLLY_TV / EPIC_MUSIC / AlrightTV, sync-check restarts.

**Rollback:** 2.3.0-pre3, or 2.2.7 (`stable`).
