# ptvencoder 2.3.0-pre7

**Pre-release on the 2.3 line = 2.3.0-pre5 + the 2.3.0-pre6 content (never published) + the fixes its gate and the
reviews found. Fixes only, no new feature.** Source: `adaptive-2.3` @ `eaa504399f` (tag `ptv-2.3.0-pre7`, Gujs/FFmpeg).
Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical to 2.3.0-pre5; `0001` carries the
change. **Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre5, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre5)** — full text in `fftools/ptvencoder-changelog.md` (sections 2.3.0-pre6 and 2.3.0-pre7):
- **T-589:** a source hole no longer adds delay for good (glo-8 TOLLY_TV / ACE_TV): the auto-bank is off by default
  (`PTV_AUTOBANK=1` brings it back) and a regulator-measured hole does not grow the cushion.
- **T-591:** a second audio's hiccup at a clock step is not its crossing; **T-599:** it acts only when another audio
  crossed (a mosaic slot's sound is no longer dark 5 s after a source excursion).
- **T-590:** no lip-sync step inside a damaged source's wobble; **T-593:** a lip-sync watch with no decision gives up.
- **T-600:** a storm of short source holes no longer darkens the audio (the "every picture late" resync needs late
  content spanning half its window; a picture shown ends a late run).
- **T-583:** the sound is continuous after a source restart that labels its audio far ahead of its pictures (labels stay
  as sent; the delivery gate holds 60 s of lead per audio track, `PTV_DELIVERY_MAXQ` still overrides).
- **T-598:** without the bank, a bursty classification lasts as long as the bank would (unregulated inputs only).
- **Log:** at start one line points to `ptvencoder -log-legend` instead of printing the compact legend; T-596 legend text.
- **Configs:** bursty channels need the `-regulate 12` opt-in (`SV_REGULATE=12`), now that the auto-bank is off by default.

**Verification:**
- Full gate (12 lanes, kit `9dad3b0`, media-v57 `59d08cd30051`, binary `ptv-2.3.0-pre7cand1` = adaptive-2.3 `eaa504399f`
  + the same 0002–0008 on upstream `6f15ff6045`): 454 keys, 448 PASS. Against the 2.3.0-pre5 baselines (keys on media-v57,
  gate on media-v55, compared key by key): 0 regressions. 2 mosaic keys (mv04-late40/sync_clean, mv04-t479v/sync_vfirst_3)
  failed once on the cross-slot audio gap under the 12-lane load, the known load-flaky class; re-run 5 binaries x 1 + pre7 x 3 more: all PASS (tests/results/rerun-230pre7; the same class failed once in the 2.2.4-pre5 gate and the pre6 key run).
  2 INVALID = vt-t590 / vt-t593 (their recordings are not in media-v57 yet; PASS on the pre6 candidate with the dev media).
  vt-t582 / vt-t584 restartlate PASS with moved numbers (T-583: labels as sent).
- New keys PASS: t583 / t583m / t583r / t583b (sound continuous), t589, t590, t591, t593, t598, prod-t516/tele_pause
  (regulated), rich2997long-t361u (the default on bursty input).
- Code review: Codex reviewed every fix and the merged candidate (no HIGH; MEDIUM items filed T-605 / T-606, LOW T-607).
- Upstream: strict `git apply` of all eight on upstream master `39c3d594c4` (2026-12-14); `make ptvencoder`:
  `2.3.0-pre7  FFmpeg N-129997-g39c3d594c4`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre7; Confluence page 349634561 republished).

**Known, open (not in pre7):** T-603 and T-597 (held for pre8), T-608 (pre5 soak: Nothing_But_Sportz read 116 s off for
~100 s after each -120 s source loop jump until a restart; the 2.2.7 twin was clean), T-605 / T-606 (review items), T-601,
T-602.
