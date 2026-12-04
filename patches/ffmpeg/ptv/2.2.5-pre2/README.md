# ptvencoder 2.2.5-pre2

**Pre-release (dev) = 2.2.5-pre1 + follower ladder rungs keep the picture rung 0 shows (T-553).** Source: `adaptive-2.2` @
`60f99a8a87` (tag `ptv-2.2.5-pre2`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are
byte-identical to 2.2.5-pre1; `0001` carries the change. This sets `dev` (owner 2026-12-04: dev stays on the 2.2 line while
2.3 soaks); `stable` stays 2.2.4.

**What changes (vs 2.2.5-pre1):**
- **T-553: follower rungs get 32 more frame-queue slots than rung 0** (`PTV_RF_SLACK`).
  - Case: cow-1 Western_Bound, 2026-12-03 13:21 CST, during the 2.2.5-pre1 soak. The source (Amagi ad breaks) moved its
    PID away and back within 7 s while the burst bank was armed. Rung 0's frame queue reached its 160-picture cap and
    stayed there for ~50 s. The log shows `[PTV-FRAMEQ] 892 pictures dropped over 59.7 s`, and rungs 1–5 repeated their
    last picture on ~450 ticks a minute: a visible stutter on the lower renditions. Rung 0 and lip sync were fine.
  - Cause: under the bank or a deep prime, rung 0 waits for space in its queue; the followers drop their oldest picture
    when full, at the same capacity. A follower takes each picture after rung 0 did. With rung 0 at its cap, every picture
    rung 0 took let the decoder hand each follower the next one before the follower had taken this tick's, and
    drop-oldest dropped exactly the picture rung 0 was showing.
  - Now a follower's queue is 32 pictures larger than rung 0's, so it always still holds the picture rung 0 shows. Single
    input with rung follow only; a mosaic is unchanged. Same code since T-498 (2.2.2).
  - Not reproduced locally: four ladder runs (pauses 3.5–6 s, bank 4.6–8.3 s, a deep prime, a smaller cap) kept rung 0
    at most at its cushion target (cap − 8); what pinned it at the cap after the flip-back is still open (T-553).
- No other change.

**Verification:**
- Ladder subset of the gate (the 23 keys that run the production 6-rung ladder: rung / hole / m1 / t512 keys, kit
  `437b2c9`, media-v55 `4e9fd1272c9e`, binary `ptv-2.2.5-pre2-t553`) against the 2.2.5-pre1 gate: 23/23 PASS, 0 regressions, 0 INVALID (one CHANGED = the same PASS over 123 windows instead of 124, `prod-t499/lv_walk400`).
  The owner chose this subset over a full gate (2026-12-04): the change touches only the follower rungs' queue size.
- Extra keys on the same binary: `rungkey.sh` with eight 5–6 s pauses (bank armed, raised cushion) PASS; T-547
  `sync_jump_return_80` PASS; T-548 `sync_skip_return_5` PASS.
- Upstream build: strict `git apply` of all eight + `make ptvencoder` on upstream master `af5109d99c` (2026-12-04) gives
  `2.2.5-pre2  FFmpeg N-129527-gaf5109d99c`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.2.5-pre2-upaf51).
- Docs audit: `docaudit.py` VERDICT PASS on the upstream binary (guide "Applies to" names 2.3.0-pre1 and 2.2.5-pre2; `[PTV-VMDOOR]` marked 2.2 only).

**Known, open:** T-553's trigger (rung 0 pinned at its cap after a fast PID flip-back). T-538, T-543, T-544, T-545.

**Rollout:** soak tier (live-transcoder + tmtg-cow-transcoder-1/2). Watch ladder channels with `PTV_DIAG=1` for
`[PTV-RUNG] rung N: … tick(s) in 60 s without rung 0's picture` and for `[PTV-FRAMEQ]` drop episodes (expected: none on a
follower). The 2.2.5-pre1 watch list still holds.

**Rollback:** 2.2.5-pre1, or 2.2.4 (`stable`).
