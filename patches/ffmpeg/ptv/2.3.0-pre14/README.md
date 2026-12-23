# ptvencoder 2.3.0-pre14

**Pre-release on the 2.3 line = 2.3.0-pre13 + sound never enters further ahead of the house than a picture may (T-664) +
the silence of a long forward step is fed at the door (T-665).** Source: `adaptive-2.3` @ `0bc135bb26` (tag
`ptv-2.3.0-pre14`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical
to 2.3.0-pre13; `0001` carries the change. **Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre13, 2.3.0-pre12,
or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre13)**: full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre14):
- **T-664:** after a source returned on a clock far ahead, with its sound before its new pictures, the track could stay
  silent for up to 46-50 minutes (FaithNFreedom_TV on pre13, Nilo_Filmes on 2.2.x). A frame further ahead than a picture
  may run now takes the newest program delay if that fits, else it is not played and the silence fill goes on
  (`[PTV-ADISC] ... sound labelled far ahead of the house`).
- **T-665:** a forward step of 0.5 to 60 s in the sound is filled with silent frames at the door
  (`[PTV-ACOMP] ... filled with silence`); before, part of the silence could stay in aresample's buffer and the audio PID
  went dark for 2-3 s on a source that keeps dropping out. Found by pre14's own first gate (T-664 brought it in).

**Verification:**
- Full gate (12 lanes, kit `8ded647`, media-v63 `cef1f16effea`) on the same fftools source (integration build
  `9e03a1f343`): 517 runs, 516 PASS, 1 FAIL = vt-t511/wildtv (KNOWN, T-511 is in 2.4.0), 0 INVALID
  (tests/results/gate-230pre14c5). Against the first pre14 gate (gate-230pre14, T-664 only, 515/517): sync_storm_2 fixed,
  no regression.
- T-665: the first 95 s of sync_storm_2 with PTV_DIAG=1: gap in 0 of 12 runs (pre14 before the fix 9 of 12, pre13 0 of 12);
  191/191 affected keys (tests/results/t665-sub5).
- T-664: keys vt-t664n / vt-t664o PASS (pre13 FAIL on both).
- Code review: Codex on T-664 and T-665 (4 rounds, last: ACCEPTABLE).
- Upstream: strict `git apply` of all eight on upstream master `3c0cce2ed2` (2026-12-23); `make ptvencoder`:
  `2.3.0-pre14  FFmpeg N-130577-g3c0cce2ed2`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre14).

**Not tested:** a source that changes its audio format during a forward step (T-665; covered by the code and its review only);
NVENC/CUDA (the gate runs on VideoToolbox: the sandbox soak covers it).

**Known, open (not in pre14):** T-659, T-660 (old, also in 2.2.7), T-511 and T-640 part 2 (2.4.0), T-642, T-647, T-641,
T-638, T-635, T-634, T-629, T-628, T-627, T-622 / T-623, T-619, T-597 (backlog).
