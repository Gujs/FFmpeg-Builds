# ptvencoder 2.3.0-pre8

**Pre-release on the 2.3 line = 2.3.0-pre7 + two fixes (T-608 from the pre5 sandbox soak, T-603 from a kit key). Fixes
only, no new feature.** Source: `adaptive-2.3` @ `29933ef5b7` (tag `ptv-2.3.0-pre8`, Gujs/FFmpeg). Eight patches for
FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical to 2.3.0-pre7; `0001` carries the change. **Moves
`dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre7, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre7)** — full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre8):
- **T-608:** an audio taken over onto an ad-break PID that appeared after start (Amagi SSAI cycle, cow-1
  Nothing_But_Sportz) keeps its lip sync: its frames inside a PES get labels from their ADTS headers, where lavf labels
  only the first (the delay had re-locked ~120 s off after the jump). Log: `[PTV-DEMUX] … stream #N now from pid 0x…
  (never probed) — labels of its frames inside a PES derived from their ADTS headers`.
- **T-603:** a source restart no longer shifts the sound by its small clock step for good (+243 ms; 2.2.7 too): in an
  event the audio opened, a step back of 0.15–2 s is repaired as a relabel only when the pictures ran on past it on their
  old timeline; otherwise labels as sent. The event line names each stream's remedy (`[s1 -0.280 s, repaired +0.301 s]`
  / `[s1 -0.221 s, the pictures did not run on past it]`).

**Verification:**
- Full gate (12 lanes, kit `20f6526`, media-v57 `59d08cd30051`, binary `ptv-2.3.0-pre8cand1` = adaptive-2.3 `2ba55903bd`
  + the same 0002–0008 on upstream `8e0b0ac187`): 457 runs, 428 PASS; against the 2.3.0-pre7 baseline 0 regressions,
  2 fixed, 0 INVALID; 3 new keys without a reference all PASS (vt-t583s back in the gate, vt-t603 two audios, vt-t603h
  relabel in HLS bursts); 6 keys PASS with changed text. (`29933ef5b7` = the candidate + changelog wording only.)
- T-603 keys: t583s / t583 / t583r / t583b, sync_arelabel std + golden, arelabel_600 (900 s + golden 150 s), bstep std/vt,
  gap_12, vnull_20, t603key, t603hkey, t603akey (two AAC tracks relabelled together): all PASS. T-608 keys (t608 v1 ×5,
  stall variant, t533 move/back): all PASS.
- Code review: Codex reviewed every fix round and the merged candidate (no HIGH); Fable reviewed the merged candidate
  (no HIGH). Accepted residuals T-611, T-612, T-614; filed T-615 and the Fable multi-audio / T-348 items (pre9).
- Upstream: strict `git apply` of all eight on upstream master `28c10b376f` (2026-12-15); `make ptvencoder`:
  `2.3.0-pre8  FFmpeg N-129999-g28c10b376f`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre8; Confluence page 349634561 republished).

**Known, open (not in pre8):** T-614 (rare packet orders where a genuine relabel goes out as sent; the line "the pictures
did not run on past it" marks each), T-615, a multi-audio witness edge and a T-348 rate reset found by the Fable review
(fixed for pre9), T-597 (backlog), T-605 / T-606 / T-611 / T-612.
