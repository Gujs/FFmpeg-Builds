# ptvencoder 2.3.0-pre12

**Pre-release on the 2.3 line = 2.3.0-pre11 + the regulator paces a source whose PCR wanders against its own pictures
by the pictures' clock (T-630) + a big video step closes on the 1 s evidence rule (T-636).** Source: `adaptive-2.3` @
`b1672ae59a` (tag `ptv-2.3.0-pre12`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are
byte-identical to 2.3.0-pre11; `0001` carries the change. **Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre11,
2.3.0-pre10, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre11)**: full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre12):
- **T-630:** some sources' PCR keeps time against the arrivals but wanders against their own video DTS (glo-8
  ForwardOps, NATiV). Paced by that PCR, the regulator's hold put the wander back on the pictures: `[PTV-TL]` slips and
  repeated pictures (ForwardOps 30 min replay on pre11: 11-29 slips, 16-39 repeats; NATiV 16 / 37). The regulator now
  measures in the stream whether the PCR and the pictures wander (video DTS − PCR against a PCR of the last 0.2 s,
  5th–95th percentile over 2 min) and which clock is the odd one against the arrivals; when the PCR is (spread > 1.2 s,
  10 s in a row) it paces by the pictures' timestamps instead: `[PTV-REG] inK its PCR wanders against its pictures … —
  paced by the pictures' clock`. Back on the PCR after 10 min of agreement, at 5 s without video timestamps, a video PID
  move or a reopen. A source whose pictures are the odd one (Reelz, Mysteria) stays on its PCR. Kill switch
  `PTV_NO_REG_CONTENTCLOCK=1`.
- **T-636:** a big step (> 2 s) the video opens on running pictures closes after 1 s of evidence when the window's own
  closing test says the video decides alone (never after an outage). A +3 s relabel on Reelz: 68 repeated pictures → 7.

**Verification:**
- Full gate (12 lanes, kit `e20ff46`, media-v58 `6bf98d596cba`, binary `ptv-2.3.0-pre12cand46i` = p12 `cbe097d379`
  (the release source minus a changelog-only commit) + the same 0002–0008): 506 runs; 502 clean. Against the cand21 gate
  on the same media (the pre11 baseline is media-v57) 0 regressions apart from the two load rows below. Not clean:
  `mv04-t469/sync_vswitch_5` (multiview cross-slot under 12-lane load; PASS solo), `vt-t636o/sync_vfirst_3` (load only,
  1 of 15 runs; explained = T-637, pre-existing hold-fill behaviour, timeline decisions identical; owner: publish, T-637
  next), `vt-t590/repeat4` + `vt-t593/stalls` INVALID (media not in the frozen set, also on cand21 = T-638).
- T-630 set (47 replays of ForwardOps / NATiV / Reelz captures at recorded arrivals, -regulate 8): 47/47 PASS (NATiV
  30 min: 2 slips before the rule can judge; djmix 7 repeats at the strict bar 30); 40 timeline gate rows PASS.
- Code review: Codex per fix and on the merged candidate (T-630 rounds 1-12 + detector redesign v1-v5 + merged-review
  checks 1-5; T-636 checks 1-7, GO); Fable merged review GO. Accepted residuals: T-635.
- Upstream: strict `git apply` of all eight on upstream master `7977671147` (2026-12-20); `make ptvencoder`: `2.3.0-pre12  FFmpeg N-130342-g7977671147`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre12; Confluence page 349634561 republished).

**Known, open (not in pre12):** T-637 (hold fill over late real audio after a short stall, load-dependent), T-638 (two
gate rows' media), T-635 (detector residuals), T-634, T-629, T-628, T-627, T-622 / T-623, T-625, T-619, T-597 (backlog).
