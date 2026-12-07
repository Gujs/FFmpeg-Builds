# ptvencoder 2.2.6

**Release on the 2.2 line = 2.2.6-pre1 unchanged (version + release notes only).** 2.2.6 = 2.2.5 + a regulated input
follows only its PCR clock measure (T-562) + the bursty-source `-regulate` advice (T-552 c, backport from 2.3.0-pre2).
Source: `adaptive-2.2` @ `44c4ad5b2e` (tag `ptv-2.2.6`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order;
`0002`–`0008` are byte-identical to 2.2.6-pre1 and 2.2.5; `0001` differs from pre1 only in the version define and the
changelog. **Moves `stable` and `dev`.** Rollback = 2.2.5.

**What changes (vs 2.2.5)** — full text in `fftools/ptvencoder-changelog.md`, details in `../2.2.6-pre1/README.md`:
- **T-562:** a regulated input follows only the regulator's PCR clock measure, never the video-arrival estimate (which read
  burst delivery as a +16 000…+19 500 ppm clock, ran the output fast, drained the queue and logged a false `[PTV-SELFHEAL]`
  with repeated pictures; 61 such SELFHEALs on 7 glo channels in 2.5 days on 2.2.1–2.2.5). No PCR measure = no follow.
- **T-552 (c):** `[PTV-BURSTY] … set -regulate Ns in the channel config` WARNING names the hold a bursty channel needs.

**Release criteria (owner 2026-11-20), met 2026-12-07:**
- **Soak of 2.2.6-pre1**, 2026-12-06 ~21:45 → 2026-12-07 21:52 CET (24 h incl. a US night), live-transcoder (8) + cow-1 (64)
  + cow-2 (29) + glo-8 (23 glo mirrors) = 124 channels: 783 clock locks, all "(measured on its PCR)", 0 on the video
  estimate; 0 crashes, 0 RUNG; every start, SELFHEAL, FRAMEQ and STEPPED matched on the same-source production control on
  2.2.5 (cor-1 / glo-1..4) or a known open item (T-564, T-567, T-568). Scans: `tests/results/canary-sweep-2.2.6-pre1/`.
- **In production conditions:** glo-1 Unique_TV (2.2.5, `-regulate 11`) locked +19 080 ppm on the video estimate 35 s after
  a restart (then SELFHEAL, 51 repeats) and −9 420 ppm an hour later; its glo-8 twin on 2.2.6-pre1: no lock.
- **Gates:** 2.2.6-pre1 full gate (440 runs) 0 regressions vs the 2.2.5-pre1 baseline; T-562 key 2.2.5 FAIL 3/3 → PASS;
  the gate carries the T-562 key since kit `a511ae0` (vt-t562/bursty, media-v56 `fb60a1aeea55`).
- **Upstream build:** strict `git apply` of all eight + `make ptvencoder` on upstream master `d27e50638c` (2026-12-07):
  `2.2.6  FFmpeg N-129643-gd27e50638c`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.2.6).
- **Release smoke** on that binary (`tests/results/keys-v55-226-release`, kit 15c280c, media-v55 `4e9fd1272c9e`, AC power):
  4/4 PASS, 0 regressions, 0 INVALID vs the 2.2.6-pre1 gate baseline (`mv-t540 starve` worst +12.0 ms, 0 of 16 beyond ±25;
  `mv-t536 slide`; `mv01 sync_clean`; `vt-t537n sync_hwflip`); pinchk 4/4; T-562 key PASS (no lock, 0 SELFHEAL, dup 0 over 715 s).
- **Docs audit** (`docaudit.py`) on that binary: VERDICT PASS (guide "Applies to" 2.2.6; Confluence page 349634561 v19).

**Known, open:** T-567 (regulator refill after a source hole drains the output cushion → repeats + SELFHEAL; more visible
with the larger `-regulate` values set on 8 glo channels 2026-12-07, same on 2.2.5), T-568 (AlrightTV audio after an ACHOP
rebuild), T-564, T-569 (the advice counts source losses as bursts → 12 s cap), T-565; T-562 (b) a burst-proof PCR measure = 2.3.

**Rollout:** channels adopt 2.2.6 at their next restart once the owner deploys it. Watch `[PTV-CLOCK]`: on regulated
channels only "(measured on its PCR)" locks remain.

**Rollback:** 2.2.5.
