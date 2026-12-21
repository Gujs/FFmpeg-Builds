# ptvencoder 2.3.0-pre13

**Pre-release on the 2.3 line = 2.3.0-pre12 + sound kept in a hold keeps the D of its read (T-637) + no dark audio PID
after a reopen with an unidentified audio (T-640 part 1).** Source: `adaptive-2.3` @ `c1e22f77c4` (tag
`ptv-2.3.0-pre13`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical
to 2.3.0-pre12; `0001` carries the change. **Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre12, 2.3.0-pre11,
or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre12)**: full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre13):
- **T-637:** the sound read during a hold (T-586 ring) is placed with the D of its read, not the D after the video's
  resync in the hold: no +1.9 s jump with silence before it after a short stall.
- **T-640 part 1:** after a reopen whose audio the probe could not identify, the audio PID went dark for 12-15 s (TV+M).
  The hold fill now closes only once a real sound frame passed the door (also through the format converter), the
  track's silence fill hands over to an open hold fill, the demux keeps feeding a track whose hold is open, and the sync
  check does not read an open hold fill. The TV+M desync itself (part 2) is left to T-643 (2.4.0).
- **Not in pre13: T-511** (carry a small audio label back step instead of trimming it). It failed the pre13 full gate:
  on an HLS segment join the source re-stamps sound and pictures together; the pictures follow, the carry kept the sound
  in place, lip sync up to 72 ms off (prod-t512/hlsjoin, hlsjoin_drop). Reverted (owner 2026-12-21), back in 2.4.0 with
  T-643. WildTV keeps pre12's behaviour (8 ms trim per join, lip sync correct).

**Verification:**
- Full gate (12 lanes, kit `1351d54`, media-v61 `8579375f470a`) on cand14 = pre13 with T-511: 510 runs, 508 PASS, 2 FAIL
  = prod-t512/hlsjoin + hlsjoin_drop. pre12 PASS on the same media; bisect: T-637 alone PASS, + T-511 FAIL identically
  (tests/results/pre13-c14gate, hlsj-*).
- After the revert, cand16 (= the release source minus the version/changelog commit, integration build + 0002–0008):
  the hlsjoin trio, vt-t640 a25 / af, vt-t637/sync_vfirst_3, rich25b / rich2997b sync_vnull_40, vt-t630/holethengap:
  9/9 PASS; vt-t511/wildtv FAIL exactly as on pre12 (KNOWN, T-511). Owner 2026-12-21: publish on these keys, no second
  full gate (the revert returns that code to pre12's).
- Code review: Codex per fix (T-637, T-511 r1-r3, T-640 3 rounds), merged review of the candidate + 2 re-checks (last:
  no findings), the T-511 revert: no findings.
- Upstream: strict `git apply` of all eight on upstream master `065ec55e1d` (2026-12-21); `make ptvencoder`: `2.3.0-pre13  FFmpeg N-130505-g065ec55e1d`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre13; Confluence page 349634561 v32).

**Known, open (not in pre13):** T-511 (2.4.0, with T-643), T-640 part 2 (2.4.0), T-642 (T-640 untested edges), T-647,
T-641, T-638, T-635, T-634, T-629, T-628, T-627, T-622 / T-623, T-619, T-597 (backlog).
