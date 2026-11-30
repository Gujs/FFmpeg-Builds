# ptvencoder 2.2.4

**Release.** Same code as 2.2.4-pre7, whose running code is 2.2.4-pre6's (pre7 changed only the `-h` and legend text);
only `PTVENCODER_VERSION` changes. Source: `adaptive-2.2` @ `073cc05652` (tag `ptv-2.2.4`, Gujs/FFmpeg). Eight patches
for FFmpeg `master`, applied in order; `0002`–`0008` are byte-identical to pre7 (and to pre6/pre5), `0001` differs from pre7
only in the version define and the changelog entry. Sets `stable` and `dev`. Released by the written criteria (owner
2026-11-20: "release needs to keep channels stable and in a/v sync"), not by sign-off.

**What 2.2.4 is** (the full list: `fftools/ptvencoder-changelog.md`, 2.2.4-pre1 … pre7), on top of 2.2.3:
- the sound continues through a video-only outage (T-529) and when it comes back inside a video-only hold (T-535);
- no output timestamp hole at a small label step on film / slower sources (T-504, holes part);
- a mosaic slot whose phase slides against the house keeps its sound in place (T-536);
- a stream whose labels flip bit 32 lands back by its partner (T-537);
- a starved mosaic slot keeps its sound with its pictures (T-540);
- `-h` lists every option, `-log-legend` names every log line (T-541).

**Verification:**
- Strict `git apply` of all eight + `make ptvencoder` on upstream master `1d375326a1` (2026-11-30):
  `2.2.4  FFmpeg N-129403-g1d375326a1`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary kept as tests/media/bin/ptv-2.2.4).
- Docs audit (`tests/kit-dev/tools/docaudit.py`) on that binary: VERDICT PASS (every option in `-h`, every log tag in the
  legend and the operator guide, the guide names 2.2.4). Operator guide + Confluence page 349634561 updated.
- **Soak of pre6** (identical running code), 2026-11-29 ~05:22 CET → 11-30 05:42 CET (24 h incl. the US night), soak tier
  live-transcoder (8) + tmtg-cow-transcoder-1 (64) + tmtg-cow-transcoder-2 (29) = 101 channels, every one on its first
  start:
  - 0 unexpected exits, 0 sync_check restarts (every rotated sync_check log since the start read), 0 fatal, 0 rung
    divergence, 0 SELFHEAL, 0 unclean, 0 held-4 s.
  - 1487 sync-check verdicts in sync, 0 `[PTV-SYNCCHK] STEPPED`; 0 of 101 channels beyond ±25 ms at the end.
  - Every lip-sync reading beyond ±25 ms is explained; all but one are a single 10 s reading with the next one back in sync:
    - source events: corrupt pictures with a +40 ms audio label step on cow-1 Curiosity_* / Catholic_History (+40..+45),
      audio label steps on Greater_Love_TV (+32/+66), The_F1rst_TV (−599..+371), PATRIOT-UPTV_HD_National (−1199, −1399;
      the 2.2.0 control on cor-2 read −865 in the same second), Growing_Your_Faith (+403), In_Wonder_US (+480), the TruBLU
      PCR jump (+33);
    - PATRIOT-LVTV_Portugal −31/−26 for 20 s while its source flapped after a 254 s loss (the 2.2.0 control read
      +384 → +5 over 2 min);
    - cow-2 MV_1x2_REVn_RacerNetwork in0: 7 single −33 ms (one-frame) readings after 14:12 CST, the sound not moved
      (re-placements ≤ 2 ms), the T-536 class; the 2.2.0 control had 501 readings beyond 25 ms there the same day.
  - **T-540 live:** cow-2 MV_2x2_TruBlue in1 ~34 late-slot re-locks on 11-29, readings within ±10 ms around each except two
    single readings (+45, +78) where the source audio stepped back 43 ms in the same second; the 2.2.0 control read up to
    ±108 ms for 20–40 s at the same moments. in0 `regulated again` ×4, readings 0.
- **pre6 full gate** (12 lanes, kit cb24587, media-v55): 438 runs, 0 regressions vs pre5, pinchk 415/415; the only FAILs
  the 2 accepted SCTE-35 KNOWN lead-outage keys. Baseline `tests/results/baselines/2.2.4-pre6/4e9fd1272c9e/gate`.
- **Smoke** on the upstream-built 2.2.4 binary: 4/4 PASS (`tests/results/keys-v55-224-up1d3`, kit d6066c0, media-v55 `4e9fd1272c9e`): `mv-t540 starve` (10 s windows worst +14.4 ms, 0 of 16 beyond ±25), `mv-t536 slide` (worst −19.7 ms), `mv01 sync_clean`, `vt-t537n sync_hwflip`; pinchk 4/4. Baseline `tests/results/baselines/2.2.4/4e9fd1272c9e/keys`.

**Known, not blocking:** T-538 (single-input status meter decay after a whole-source hole with a new-domain return),
T-539 (design question: source audio labels far behind PCR), the T-504 damage-era 2:1 part, a film lip-sync judge, T-533
not yet exercised live; the REVn one-frame meter samples (above). Pre-existing, unchanged since pre5: `[PTV-SYNCCHK] …
undecided … no picture pairs with this sound` repeats on four cow-1 channels with long picture-less stretches (same counts
on the pre5 days).

**Rollout:** production in the usual order (cor-1/2, then one glo box for ~24 h, then the rest). Watch: no sync-check
restart (wire or lipsync) and the sync_check lipsync ALERT lines.
**Rollback:** 2.2.4-pre7 / pre6 (same running code) or 2.2.3 (`patches/ptv/2.2.3`, the previous stable).

**Support scripts:** run with the transcoder repo's current `ptvencoder.sh` and `sync_check.sh`.
