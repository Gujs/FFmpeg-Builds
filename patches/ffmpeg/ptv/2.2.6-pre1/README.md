# ptvencoder 2.2.6-pre1

**Pre-release on the 2.2 line = 2.2.5 + a regulated input follows only its PCR clock measure (T-562) + the bursty-source
`-regulate` advice (T-552 c, backport from 2.3.0-pre2).** Source: `adaptive-2.2` @ `273dacc223` (tag `ptv-2.2.6-pre1`,
Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order; `0002`–`0008` are byte-identical to 2.2.5; `0001` carries
the change. **Moves `dev`** (soak tier first, owner 2026-12-06: 2.2.6-pre1 soaks before any 2.3 pre); `stable` stays 2.2.5.
Rollback = 2.2.5.

**What changes (vs 2.2.5)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-562: a regulated input follows only the regulator's PCR clock measure, never the video-arrival estimate.** glo-8
  Unique_TV (2026-12-06): a realtime source delivered in bursts (stalls up to 4.8 s, longer than the measure's 2 s bins) had
  its PCR measure refused; clock follow fell back to the video estimate, which read the bursts as +16 000 ppm, ran the
  output ~1.6 % fast, drained the hold and the frame queue and logged a false `[PTV-SELFHEAL]` with repeated pictures.
  Production: 61 SELFHEALs during a clock lock on 7 glo channels in 2.5 days, every build since 2.2.1. A regression of
  0.9.15.3's rule (never follow the video estimate on a bursty channel), lost when 2.2.0's regulator replaced the bank.
  Now: no PCR measure = no follow on a regulated input. Unregulated inputs and mosaics unchanged.
- **T-552 (c): the log says which `-regulate` a bursty channel needs** — once a minute, when the last 10 minutes hold at
  least 3 input stalls of ≥ 1.5 s and the worst is longer than the hold: a WARNING
  `[PTV-BURSTY] inN bursty source: … set -regulate Ns in the channel config (fixed delay +x s)`. Log only.

**Verification:**
- **T-562 key** (`t562key.sh`: the captured glo-8 source replayed on its recorded arrival times, `-regulate 8`, the glo-8
  production command with VideoToolbox): 2.2.5 FAIL 3/3 (lock +19 492 ppm, SELFHEAL, 17–48 repeated pictures) → PASS (no
  lock, 0 SELFHEAL, 0 repeats, lip sync 0 ms).
- Key subset on the candidate: both T-552 keys + all 9 regulated gate keys (single input, wrap, mosaic) 11/11 PASS, pinchk 11/11.
- **Full gate** (12 lanes, kit `15c280c`, media-v55 `4e9fd1272c9e`, binary `ptv-2.2.6-pre1cand1` = the same `fftools/`
  code on upstream 8538c65284) against the 2.2.5-pre1 gate baseline: 440 runs, **0 regressions, 0 INVALID**. The only real
  FAILs are the two owner-accepted SCTE-35 lead-outage lines (rich25b `sync_flapping`, rich2997long-settle
  `sync_burst_once_6`; both in the baseline); 14 more non-PASS counts are `ACCEPTANCE (…): PASS` lines the parser scores as
  FAIL (T-563); `mv-t540/starve/sync_clean` "drift NOT MEASURED" = a driftcheck crash on the starve run's empty tail, in
  every gate since 2.2.4-pre6 (that key's verdict PASS).
- Upstream build: strict `git apply` of all eight + `make ptvencoder` on upstream master `664db42f0f` (2026-12-06):
  `2.2.6-pre1  FFmpeg N-129633-g664db42f0f`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.2.6-pre1).
- Docs audit (`docaudit.py`) on that binary: VERDICT PASS (guide "Applies to" names 2.2.6-pre1, 2.2.5 and 2.3.0-pre2;
  Confluence page 349634561 republished from it).
- Smoke on the upstream-built 2.2.6-pre1 binary (`tests/results/keys-v55-226pre1-up664d`, kit 15c280c, media-v55): 4/4 PASS (`mv-t540 starve` worst +14.4 ms, 0 of 16 beyond ±25; `mv-t536 slide` worst −19.8 ms; `mv01 sync_clean`; `vt-t537n sync_hwflip`), pinchk 2/2, 0 regressions vs the gate; T-562 key PASS on it (no lock, 0 SELFHEAL, dup 0).

**Known, open:** T-564 (glo-8 RaceCentral_TV lip sync +30–40 ms for 2.5 h on a corrupt source, 2.2.5; not started),
T-561 (2.3), T-553's trigger, T-538, T-543, T-544, T-545; T-562 (b) a burst-proof PCR measure = 2.3.

**Rollout:** soak tier (live + cow-1/2 + glo-8), then by the release criteria. Watch: `[PTV-CLOCK]` — on regulated
channels only "(measured on its PCR)" locks should remain; glo-8 Unique_TV no SELFHEAL; `[PTV-BURSTY] … set -regulate`
lines name the channels that need a larger D.

**Rollback:** 2.2.5 (`stable`).
