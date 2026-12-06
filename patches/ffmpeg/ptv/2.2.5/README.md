# ptvencoder 2.2.5

**Release.** Same code as 2.2.5-pre2; only `PTVENCODER_VERSION` changes. Source: `adaptive-2.2` @ `ef388148a9` (tag
`ptv-2.2.5`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order; `0002`–`0008` are byte-identical to 2.2.5-pre2
(and pre1), `0001` differs from pre2 only in the version define and the changelog entry. Sets `stable` and `dev`. Released
by the written criteria (owner 2026-11-20: "release needs to keep channels stable and in a/v sync"), not by sign-off.

**What 2.2.5 is** (the full list: `fftools/ptvencoder-changelog.md`, 2.2.5-pre1 + pre2), on top of 2.2.4:
- a return after a loss is one program event; every stream is placed from the same return (T-547);
- the fill during a loss follows the output clock (T-542);
- follower ladder rungs keep the picture rung 0 shows: their frame queues are 32 pictures larger (T-553).

**Verification:**
- Strict `git apply` of all eight + `make ptvencoder` on upstream master `8538c65284` (2026-12-06):
  `2.2.5  FFmpeg N-129609-g8538c65284`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary kept as tests/media/bin/ptv-2.2.5).
- Docs audit (`docaudit.py`) on that binary: VERDICT PASS (guide "Applies to" names 2.3.0-pre2 and 2.2.5; Confluence page 349634561 republished from it).
- **Soak of pre2** (identical running code), 2026-12-04 ~19:35 CET → 2026-12-06 12:11 CET (~40.5 h incl. two US
  nights), soak tier live-transcoder (8) + tmtg-cow-transcoder-1 (64) + tmtg-cow-transcoder-2 (29) = 101 channels, every
  one on its first start, plus perception-glo-transcoder-8 (23 glo mirrors) from 2026-12-06 08:43 GMT:
  - 0 cores, 0 restarts, 0 fatal, 0 unclean, 0 `[PTV-RUNG]` (2.2.5-pre1 had 10 in 30 h = T-553), 0 sync-check desync
    verdicts; 5502 sync-check verdicts in sync.
  - 1.87 M lip-sync readings, 202 beyond ±25 ms on 20 channels; all but the TruBlue run below are single 10 s readings at a
    source event (corrupt pictures or sound, source audio label steps, stalls, losses).
  - 10 `[PTV-SYNCCHK] STEPPED`, each the corrector doing its job:
    - cow-1 Law&Crime 2026-12-05 18:41 local: a real source audio step back (−149/−170 ms, the audio repeats) after a 12 s
      video loss; stepped −170 ms 4.1 s after the event, in sync 3 s later. The cor-1 control on the same feed stayed at
      −172 ms.
    - glo-8 AlrightTV ×9: the T-544 pattern (relabel −1.5 s, the repair undone in legs); each leg was stepped within
      ~3–6 s. 2.2.4 in production was off for 5 and 21 min on the same pattern.
  - One long run: cow-2 MV_2x2_TruBlue slot in1 (the same Law&Crime feed) read −170 ms for ~10 min after that step; the
    cor-2 control (2.2.0) read −156..−163 ms for 13 min on the same event. No worse than before; a mosaic slot has no quick
    correction yet (T-561, 2.3).
  - One `[PTV-FRAMEQ]` episode on the same mosaic (2026-12-05 15:17:25 CST, 30 pictures over 1.0 s) while slot in1's
    source flapped; the cor-2 control (2.2.0) logged the identical episode in the same second.
  - One `[PTV-SELFHEAL]` re-prime: glo-8 Unique_TV 2026-12-06 11:00:44 GMT. A bursty, regulated source running ~−1.4 %
    that clock follow had locked at +1.6 % for 4 min drained the frame queue; ~13 repeated pictures, lip sync 0
    throughout. Production shows the same on every build: in 2.5 days 61 SELFHEALs during a clock lock on 7 glo channels
    running pre-2.2, 2.2.0, 2.2.2 and 2.2.4, incl. glo-1 Unique_TV on 2.2.0 at +1.7 % (T-562).
- 2.2.5-pre1 full gate: 0 regressions vs 2.2.4. 2.2.5-pre2 ladder subset: 23/23 PASS (owner's choice for a queue-size
  change).
- Smoke on the upstream-built 2.2.5 binary: 4/4 PASS (`tests/results/keys-v55-225-up8538`, kit a9420b2, media-v55 `4e9fd1272c9e`): `mv-t540 starve` (10 s windows worst +12.9 ms, 0 of 16 beyond ±25), `mv-t536 slide` (worst −19.7 ms), `mv01 sync_clean`, `vt-t537n sync_hwflip`; pinchk 4/4. 0 regressions vs the 2.2.4 keys baseline.

**Known, not blocking:** T-553's trigger (rung 0 pinned at its cap after a fast PID flip-back; the pre2 slack covers it),
T-558 (a follower can lose the parked picture after ≥ cap+32 new pictures in one park; the key never reaches it on 2.2,
whose queues stay at cap − 8; fixed in 2.3.0-pre2), T-561, T-562 (clock follow can lock a wrong-sign rate on a bursty regulated source → one SELFHEAL re-prime), T-538, T-543, T-544, T-545.

**Rollout:** production in the usual order (cor-1/2, then one glo box for ~24 h, then the rest). Watch: no sync-check
restart (wire or lipsync), the sync_check lipsync ALERT lines, and `[PTV-RUNG]` / `[PTV-FRAMEQ]` on ladder channels.
**Rollback:** 2.2.5-pre2 (same running code) or 2.2.4 (`patches/ptv/2.2.4`, the previous stable).

**Support scripts:** run with the transcoder repo's current `ptvencoder.sh` and `sync_check.sh`.
