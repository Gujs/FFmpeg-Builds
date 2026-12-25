# ptvencoder 2.4.0-pre1

**First pre-release of the 2.4 line = 2.3.0-pre15 + the audio frame sync (T-643), off unless the channel sets `PTV_AFS=1`.**
Source: `adaptive-2.4` @ `0e061484e4` (tag `ptv-2.4.0-pre1`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0008` are byte-identical to 2.3.0-pre15. **Does not move `dev`** (stays 2.3.0-pre15, the 2.3
soak candidate) nor `stable` (2.2.7): build it with `PTV=2.4.0-pre1`. Rollback = without `PTV_AFS=1` (the 2.3 sound path), or
2.3.0-pre15 / 2.2.7.

**What changes (vs 2.3.0-pre15)**: full text in `fftools/ptvencoder-changelog.md` (section 2.4.0-pre1):
- **T-643:** one rule for the sound: every frame is played at its place, whatever the input did. Missing sound is silence for
  as long as it is missing; the fills and the corrector are off, the post-event sync check only observes. Mosaic too.
- **T-656 and related:** a step back of the sound's labels alone is played as sent and repaired once, only on lasting evidence
  against the pictures.
- **T-670:** sound a source sends late against its pictures is waited for (at most 3 s), not dropped.
- **T-511:** label jitter below 3/4 of a frame no longer cuts the sound (WildTV).
- With and without the switch: T-652, T-661, and an audio thread that cannot be created no longer blocks the demuxer.

**Verification** (this patch set built on upstream `d48b0466c0`):
- Full gate with `PTV_AFS=1` (12 lanes, kit `70df59b`, media-v63 `cef1f16effea`): 534 runs, 534 PASS, 0 INVALID
  (tests/results/gate-240pre1c5), vt-t511/wildtv for the first time.
- Switch off: 193 related keys on this build (late sound, timeline, mosaics, captions): 193 PASS (tests/results/off-240pre1c5).
  An earlier build of this line ran the full gate with the switch off: 520 runs, 518 PASS (vt-t511/wildtv, the same as on 2.3;
  vt-t637/sync_vfirst_3, the known ruler artifact T-648).
- Captions: kit t678key.sh, 367 of 367 rows.
- Code review: Codex on every part (last: accepted).
- Upstream: strict `git apply` of all eight on upstream master `efe92f0475` (2026-12-25); `make ptvencoder`: `2.4.0-pre1  FFmpeg N-130758-gefe92f0475`.
- Docs audit (`docaudit.py`): VERDICT PASS.

**Not tested:** NVENC/CUDA (the gate runs on VideoToolbox); never run on a live channel yet.

**Known, open:** each time a source's lateness is learned a short piece of sound is lost, mostly well under 1 s; a bursty input
can leave +-25 ms for single flashes (T-651); a track without an audio filter graph at the output rate stays on the 2.3 sound
path; the backlog of 2.3.0-pre15.
