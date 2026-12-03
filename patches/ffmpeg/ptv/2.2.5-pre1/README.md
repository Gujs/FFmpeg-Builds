# ptvencoder 2.2.5-pre1

**Pre-release (dev) = 2.2.4 + a return after a loss is one program event (T-547) + the silence fill follows the output
clock (T-542).** Source: `adaptive-2.2` @ `c655e9b789` (tag `ptv-2.2.5-pre1`, Gujs/FFmpeg). Eight patches for FFmpeg
`master`, applied in order. `0002` and `0004`–`0008` are byte-identical to 2.2.4. `0003` is re-exported on the new upstream
(`libavcodec/nvenc.h` context moved upstream; its changed lines are identical, source branch `nvenc-regcache` merged with
upstream `b43823c32e`). `0001` carries the change. This sets `dev`; `stable` stays 2.2.4.

This is the first step of the re-acquire redesign (owner 2026-12-02: one universal rule for source loss and return, as
professional encoders do; no case rules, no new switches). Plan: the shared Claude Doc "ptvencoder — re-acquire redesign".

**What changes (vs 2.2.4):**
- **T-547: a return after a loss is one program event.**
  - Case: glo-1 AFC-ANG-ONEPA-TV+M (2026-12-02). The source came back after a 90 s loss on a timeline +42 700 s ahead, the
    sound 12 s before the picture. The sound opened a timeline window alone and closed it without the picture, so it was
    left with its labels as sent. The T-535 path then played it through the hold. The picture came back as a second
    single-stream step, and only the picture was mapped onto the house. Result: `lipsync=` +27 553 065 ms, the sound dead,
    and a sync_check restart after 8 min.
  - Now: while the source is held, a window opened by the sound waits for the picture and runs its 1–3 s from the picture's
    arrival. There is no cap on the wait. When the window is full the oldest held sound is dropped, and the hold covers it
    with silence. The result is one offset for every stream.
- **T-542: the silence fill follows the output clock.**
  - Case: glo-4 ENT-JHONATHAN-RA_TIM_BUM (2026-11-30). The audio PID was gone while the house followed a source running
    +6715 ppm fast. The silence fill synthesized the wall time, which is 0.4 s/min too little sound. The early-video hold
    grew to 12 s, sync_check read the wire 3.9 s apart, and it restarted the channel.
  - Now: the fill covers the output clock's progress (single input; a mosaic slot keeps the wall).
- No other change.

**Verification:**
- **New keys** (dev media `tests/media/dev/k547`, `k542`; production filter graph, VideoToolbox):
  - T-547: `sync_jump_return_80` on rich2997b, the return rebased +42 700 s, the picture 25 s after the sound.
    - 2.2.4: FAIL (45 flashes without their beep, lipsync +26 103 126 ms, the corrector disarmed, the sync check
      undecided for good).
    - 2.2.5-pre1: PASS (one program event, lip sync +1 ms after the return).
  - T-542: `sync_audio_gap_600` on rich2997long, sender +6715 ppm.
    - 2.2.4: the early-video hold grew 0 → 1954 ms in 10 min, and sync_check D read −2.43 s when the sound returned.
    - 2.2.5-pre1: the hold stays flat at ~730 ms, and D stays within +0.25 s.
- **Full gate** (12 lanes, kit `adc3ba1`, media-v55 `4e9fd1272c9e`, binary `ptv-2.2.5-pre1cand3`, 2026-12-03 02:20 →
  05:09): 438 runs, VERDICT PASS. Against 2.2.4-pre6 (the same running code as 2.2.4): 438 pass→pass, 0 regressions, 0 FAIL.
  pinchk 438/438.
  - The first gate of an earlier candidate found one regression, `vt-t537/sync_hwflip` (a 4.24 s video PTS hole). It came
    from an extra rule: after a loss, every crossed audio joins the picture's offset. No key needed that rule, and it is not
    in this set.
- **Upstream build:** strict `git apply` of all eight + `make ptvencoder` on upstream master `b43823c32e` (2026-12-03) gives
  `2.2.5-pre1  FFmpeg N-129468-gb43823c32e`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.2.5-pre1).
  - Smoke on that binary (`scratchpad smoke225`, three lanes at once):
    - T-547 key: PASS (68/68 pairs, lip sync after the return +1.8 ms median).
    - T-548 key `sync_skip_return_5`: PASS.
    - T-542 key: the hold stays flat at ≤ 668 ms, and sync_check D reads +0.14 / −0.01 s when the sound returns (2.2.4:
      −2.43 s).
    - The T-542 key's fixture verdict FAILs on every build ("drift markers missing" while the sound is gone for 600 s by
      design). Its judge is the hold and D.
- Docs audit (`tests/kit-dev/tools/docaudit.py`) on that binary: VERDICT PASS. The operator guide names 2.2.5-pre1.

**Known, open:** the re-acquire redesign phases 3–6 (one map for every stream, the copy/record window made permanent; see
the Claude Doc). T-538 (single-input `lipsync=` decays after a whole-source hole in a new time domain; meter only). T-543,
T-544, T-545.

**Rollout:** soak tier (live-transcoder + tmtg-cow-transcoder-1/2).
- Watch every `[PTV-TL]` program event after a source loss: one event, then `lipsync=` within ±25 ms within 10 s.
- Watch channels with long audio-PID outages: the `VDLV` hold stays flat, and there are no sync_check restarts when the
  sound returns.
- The 2.2.4 watch lists still hold.

**Rollback:** 2.2.4 (`stable`).
