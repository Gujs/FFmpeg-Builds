# ptvencoder 2.3.0-pre9

**Pre-release on the 2.3 line = 2.3.0-pre8 + the fixes from the pre8 code reviews (T-603 multi-audio, HE-AAC rate).
Fixes only, no new feature.** Source: `adaptive-2.3` @ `88a52e87c4` (tag `ptv-2.3.0-pre9`, Gujs/FFmpeg). Eight patches
for FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical to 2.3.0-pre8; `0001` carries the change.
**Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre8, 2.3.0-pre7, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre8)** — full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre9):
- **T-603:** two audio tracks relabelled together on running pictures are repaired together. Before, the second
  (low-bitrate) track could close the event before a picture arrived after it and went out as sent, |step| out of lip
  sync against the first, repaired track. A track shares the first one's evidence only when its run began with it, or
  has the same step (within 150 ms) while the pictures still ran (within 300 ms of a picture), and only when the first
  track's step was accepted.
- **HE-AAC re-timing across one damaged packet** (T-608 follow-up): a packet without an ADTS header on an AAC stream
  read from its own PID no longer resets its learnt ADTS rate (the T-348 re-timing dropped out for 3 frames).

**Verification:**
- Full gate (12 lanes, kit `3093c6a` = `20f6526` + vt-t603a, media-v57 `59d08cd30051`, binary `ptv-2.3.0-pre9cand2` =
  adaptive-2.3 `f3d406b6fd` + the same 0002–0008 on upstream `28c10b376f`): 458 runs, 428 PASS; against the 2.3.0-pre8
  baseline 0 regressions, 0 INVALID; the new key vt-t603a (two AAC tracks −303 ms together: both repaired) PASS; 6 keys
  PASS with changed text. (`88a52e87c4` = the candidate + changelog wording only.)
- Keys: t583s / t583 / t583r / t583b, sync_arelabel std + golden, arelabel_600 golden 150 s, bstep std/vt, gap_12,
  vnull_20, t603key, t603hkey, t603akey, t608key: all PASS.
- Code review: Fable + Codex reviewed the merged candidate (no HIGH); Codex's two MEDIUMs fixed (`f3d406b6fd`) and
  re-checked (no HIGH). Residuals filed as T-616 (with T-614 / T-615).
- Upstream: strict `git apply` of all eight on upstream master `28c10b376f` (2026-12-15); `make ptvencoder`:
  `2.3.0-pre9  FFmpeg N-129999-g28c10b376f`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre9; Confluence page 349634561 republished).

**Known, open (not in pre9):** T-614, T-615, T-616 (rare packet orders around the T-603 witness), T-597 (backlog),
T-605 / T-606 / T-611 / T-612.
