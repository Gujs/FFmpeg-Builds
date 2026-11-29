# ptvencoder 2.2.4-pre6

**Pre-release (dev) = 2.2.4-pre5 + a starved mosaic slot keeps its sound with its pictures (T-540).**
Source: `adaptive-2.2` @ `f482164048` (tag `ptv-2.2.4-pre6`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in
order. `0002`–`0008` are byte-identical to 2.2.3 / 2.2.4-pre1..pre5; `0001` carries the change. This sets `dev`; `stable`
stays 2.2.3.

**What changes (vs pre5):**
- **T-540: the sound of a starved mosaic slot follows its pictures again.**
  - Case: cow-2 MV_2x2_TruBlue in0 (2.2.4-pre5, 2026-11-28). After a regulator re-entry the source ran ~-4600 ppm with the
    slot's buffer empty. Each picture came a little later than the one before (up to 2 ticks late before the slot
    re-locks, +100 ms every ~20 s) while the sound stayed: `lipsync=` +33..+48 ms (sound early) for 40 s. cor-2 runs the
    same mosaic on 2.2.0 and stayed within +-25 ms through the same source events.
  - Cause: 2.2.4-pre4 (T-536) placed the sound on the 60 s mean of the pictures' place inside the pick window only;
    pictures shown past the window moved nothing.
  - Now: the sound follows their lateness past the mean (~0.27 s average, up to 0.5 s late). Inside the window nothing
    changes from pre4/pre5 (the T-536 sliding-phase fix stays).
  - A lag step takes that lateness in. 2.2.3 carried it across the step: the sound 50..78 ms behind the pictures at every
    re-lock of a starved slot.
  - The slot's `lipsync=` meter re-seeds its picture side when the sound moves for this; it otherwise trailed the ramp by
    tens of ms (2.2.3 read +24..+40 ms on the starved slot, the ruler ~0).
- No other change.

**Verification:**
- **New key** `mv-t540/starve` (kit `cb24587`, media-v55 `4e9fd1272c9e`): the production 1x2, every source 1.1 % slow, 190 s;
  every 10 s window within +-25 ms, every marker within +-40, the slot's meter on the ruler.
  - 2.2.4-pre5 FAIL (windows +51 ms, markers +93) -> PASS (windows <= +15 ms, markers <= +36, meter -2.0 ms vs ruler +0.9).
  - 2.2.3 FAIL (markers -75 at every re-lock, meter -11.0 vs ruler -1.6). At 1.5 % slow the fix: windows <= +14.5, markers <= +31.
- **Mosaic + smoke batch** (`tests/results/keys-pre6cand`, 12 lanes): every mosaic key of the gate (61), `mv-t540` and the
  pre5 smoke set, 82 keys: 80 PASS.
  - `mv-t536 slide` worst -20.0 ms (263 markers within +-21); T-537, T-530, T-533, T-504, T-535 keys all PASS.
  - 2 FAIL under the 12-lane load, both "multiview cross-slot", both PASS 3 of 3 on re-runs (`keys-pre6cand-rr1..3`):
    `mv04/sync_flapping` (slot 3 started with 48 repeated pictures and a 2.9 s buffer before any event, then the backlog
    rule cut it -1880 ms) and `mv04-t479v/sync_vfirst_3` (one 121 ms audio gap on slot 1, a slot with no event and no sound
    re-placement — the changed code did not act there). Neither key failed in any earlier gate: the full gate checks them
    under load again.
- **Upstream build:** upstream master moved to `fd87ea0c4c`. Strict `git apply` of all eight + `make ptvencoder` there gives
  `2.2.4-pre6  FFmpeg N-129353-gfd87ea0c4c`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.2.4-pre6).
  - 4 keys re-run on that binary (`tests/results/keys-v55-224pre6-upfd8`): 4/4 PASS (`mv-t540 starve` windows <= +15.2 ms,
    markers <= +32.7; `mv-t536 slide` worst -19.7 ms; `mv01 sync_clean`; `vt-t537n sync_hwflip`).

**Known, open:** T-538 (single-input `lipsync=` decays over ~4 min after a whole-source hole in a new time domain; meter
only). T-539 (audio labels 24 s behind the PCR: restart loop; design question). T-504 damage-era 2:1 part. A film lip-sync
judge. The full 12-lane gate of this binary.

**Rollout:** soak tier (live-transcoder + tmtg-cow-transcoder-1/2). Watch: cow-2 MV_2x2_TruBlue in0 after `[PTV-REG]
regulated again` (status `lipsync=` within +-25 ms, the same moments on cor-2's 2.2.0 as the control); every starved slot's
re-lock (`late for 1 s`) followed by a reading within +-25 ms; the pre1–pre5 watch lists still hold.

**Rollback:** 2.2.4-pre5, or 2.2.3 (`stable`).
