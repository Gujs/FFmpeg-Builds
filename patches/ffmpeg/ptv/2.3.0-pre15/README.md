# ptvencoder 2.3.0-pre15

**Pre-release on the 2.3 line = 2.3.0-pre14 + sound that comes late next to its pictures is played, not silenced (T-672,
T-673) + captions on FFmpeg's reworked EIA-608 decoder (T-678).** Source: `adaptive-2.3` @ `f9145094c0` (tag `ptv-2.3.0-pre15`, Gujs/FFmpeg). Eight patches for FFmpeg `master`,
applied in order. `0001` carries the change. `0004` is re-exported for the AAC decoder upstream changed on 2026-12-18..21
(new context, plus a fix the new decoder needs: an unexpected
element left from an earlier frame is dropped, else a later larger layout could play its old sound); the other six are byte-identical to 2.3.0-pre14. **Moves `dev`**; `stable` stays 2.2.7.
Rollback = 2.3.0-pre14 or 2.2.7 (`stable`), but see "Older sets" below.

**What changes (vs 2.3.0-pre14)**: full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre15):
- **T-672:** on a source below real time whose sound is sent behind its pictures, the silence fill ran past the sound still
  to come: silent with live pictures (ForwardOps_TV, 20 minutes). The fill now stays as far behind as the sound comes late
  (at most 4 s).
- **T-673:** a source whose sound pauses 9-15 s and then comes in one piece, a part missing, was MUTED again at every hole
  (Fe_TV, silent for hours). Late sound with a part lost now goes out by its own labels.
- **T-678:** built on upstream newer than 2026-12-16 (2.3.0-pre10 to pre14), closed captions lost every row but the last,
  and nearly all text at 59.94 fps. FFmpeg's decoder now sends each row as its own event and takes pictures without caption
  data for lost data. Whole screens are put together again; only pairs that carry data are decoded.

**Older sets on today's upstream:** `0004` of 2.3.0-pre14, 2.2.7 and older does not apply on upstream master since the
AAC changes of 2026-12-18..21 (seen on `d48b0466c0`). A new build of them needs an older upstream checkout or the packages already built.

**Verification:**
- Full gate (12 lanes, kit `70df59b`, media-v63 `cef1f16effea`) on `4030140305` = this source without T-678
  (integration build `b96cfc803e`): 528 runs, 527 PASS, 1 FAIL = vt-t511/wildtv (KNOWN, the same numbers as in pre14; fixed in 2.4.0), 0
  INVALID (tests/results/gate-230pre15c1). No regression against pre14's gate; the 11 new keys PASS.
- The gate tree sits on upstream of 2026-10-04, so 433 of the 528 keys also ran on this patch set built on the current upstream
  (the 216 real-source keys before T-678: 215 PASS, the one FAIL = T-678 itself; the 217 caption, teletext and mosaic keys on this very source: 217 PASS)
- T-678: kit t678key.sh, 367 finished caption rows of four sources as with the decoder before the rework (the build without
  the fix: 271)
- `0004` on the new decoder: stereo LC and HE-AAC with a wrong 7.1 header decode sample-exact, a single wrong frame stays
  rejected, healthy sound is identical with the option on and off, no stale sound after a
  layout change (kit tol71.sh, tolstale.sh).
- Code review: Codex on T-672 / T-673 (6 rounds, last: clean), T-678 (2 rounds, three points fixed, last: pass) and on the `0004` re-export (3 rounds, two faults found and fixed, last: accepted).
- Upstream: strict `git apply` of all eight on upstream master `657dcc394f` (2026-12-25); `make ptvencoder`:
  `2.3.0-pre15  FFmpeg N-130755-g657dcc394f`, short run (captions, clock jump, video switch; single input only) PASS. The 433 keys ran on `d48b0466c0`, five commits earlier.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre15).

**Not tested:** NVENC/CUDA (the gate runs on VideoToolbox: the sandbox soak covers it).

**Known, open:** a real change of the sound's clock within 30 s of a pause, on a source whose sound is always seconds behind
its pictures, goes out as sent; T-674 (`lipsync=` is wrong on a source below real time, the output is in sync); T-511 and
T-640 part 2 (2.4.0); the backlog of 2.3.0-pre14.
