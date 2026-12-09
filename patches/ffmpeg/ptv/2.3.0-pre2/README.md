# ptvencoder 2.3.0-pre2

**Pre-release on the 2.3 line = 2.3.0-pre1 + bursty-source advice (T-552 c) + follower rungs keep rung 0's picture
(T-553, T-558) + dead absorber code removed (T-454).** Source: `adaptive-2.3` @ `987b9f6843` (tag `ptv-2.3.0-pre2`,
Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical to 2.2.5 (and
2.2.5-pre1/pre2, 2.3.0-pre1); `0001` carries the change. **This does NOT move `dev`** (owner 2026-12-04: `dev` stays on the
2.2 line while 2.3 soaks); build it with `PTV=2.3.0-pre2`. `stable` = 2.2.5. Rollback = 2.3.0-pre1, or 2.2.5 (there is
no switch back to the old clock inside 2.3).

**What changes (vs 2.3.0-pre1)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-552 (c): the log says which `-regulate` a bursty channel needs.** Once a minute, when the last 10 minutes hold at
  least 3 input stalls of ≥ 1.5 s and the worst is longer than the hold, a WARNING
  `[PTV-BURSTY] inN bursty source: … set -regulate Ns in the channel config (fixed delay +x s)`. Advice only: the burst
  buffer stays a per-channel opt-in (owner 2026-12-04); a default channel never keeps a grown delay.
- **T-553: follower rungs get 32 more frame-queue slots than rung 0** (`PTV_RF_SLACK`; single input with rung follow,
  mosaic unchanged). Same fix as 2.2.5-pre2 (cow-1 Western_Bound 2026-12-03: rungs 1–5 repeated ~450 ticks a minute).
- **T-558: a follower takes the picture rung 0 parks out of its queue.** When rung 0 held its next picture out of its
  queue (behind a content gap / the pulldown lookahead) and a queue's worth of newer pictures arrived during that park, a
  follower dropped that picture and repeated its last one until rung 0 moved on. The per-tick record now names the parked
  picture and the follower pulls its copy too. Key: 3.3× over-delivery 30 → 0 rung misses, `PTV_FRAMEQ=64` 106 → 0.
  2.2 has the same follower code but its queues never fill on this key, so 2.2.5 does not carry it.
- **T-454:** dead per-stream absorber state removed from `demux_unwrap` (and the switch `PTV_NO_PESTAIL`); no behaviour
  change.

**Verification:**
- Full gate (12 lanes, kit `a9420b2`, media-v55 `4e9fd1272c9e`, binary `ptv-2.3.0-pre2cand2` = the same `fftools/` tree)
  against the 2.3.0-pre1 gate baseline: 440 runs, **0 regressions, 0 INVALID**, 2 new keys PASS (T-552
  `sync_bursty_6`, `sync_stop_20`), 3 "FAIL changed" that are PASS with near-identical numbers (`mv-t540/starve`,
  `lv_walk400`, `lv_walk400_pause`). The only real FAIL is the known rich25b `sync_flapping` SCTE-35 lead-outage line
  (in the baseline too; owner rule: a cue keeps the source lead). 15 of the 16 non-PASS counted by `compare22.py` are
  `ACCEPTANCE (…): PASS` lines its parser scores as FAIL on both sides (T-563).
- T-558 keys: `rungkey.sh` over-delivery 3.3×, `PTV_FRAMEQ=64` (two runs), eight 2–2.7 s pauses: all PASS, rung misses 0;
  the per-rung tick judge PASS on every rung where 2.2.1 failed four of five.
- Upstream build: strict `git apply` of all eight + `make ptvencoder` on upstream master `8538c65284` (2026-12-06):
  `2.3.0-pre2  FFmpeg N-129609-g8538c65284`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.3.0-pre2).
- Docs audit (`docaudit.py`) on that binary: VERDICT PASS (guide "Applies to" names 2.3.0-pre2 and 2.2.5; Confluence page 349634561 republished from it).
- Smoke on the upstream-built 2.3.0-pre2 binary: 4/4 PASS (`tests/results/keys-v55-230pre2-up8538`, kit a9420b2, media-v55): `mv-t540 starve` (worst +14.9 ms, 0 of 16 beyond ±25), `mv-t536 slide` (worst −19.7 ms), `mv01 sync_clean`, `vt-t537n sync_hwflip`; pinchk 4/4; 0 regressions vs the gate.

**Known, open:** T-561 (a mosaic slot has no quick lip-sync correction yet), T-562 (clock follow on a bursty regulated
source), T-553's trigger, T-538, T-543, T-544, T-545.

**Rollout:** soak tier only, channel by channel with `PTV=2.3.0-pre2` (as 2.3.0-pre1). Watch: `[PTV-TL]` D changes,
`[PTV-BURSTY]` advice lines (expected only on bursty sources), `[PTV-RUNG]` / `[PTV-FRAMEQ]` on ladder channels,
sync-check restarts.

**Rollback:** 2.3.0-pre1, or 2.2.5 (`stable`).
