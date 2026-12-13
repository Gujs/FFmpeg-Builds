# ptvencoder 2.3.0-pre5

**Pre-release on the 2.3 line = 2.3.0-pre4 + one hole, one behaviour (T-579), no new feature.**
Source: `adaptive-2.3` @ `a93c847c49` (tag `ptv-2.3.0-pre5`, Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in
order. `0002`, `0003`, `0005`–`0008` are byte-identical to 2.3.0-pre4; `0001` carries the change; `0004` (aac-tolerant) is
re-exported on the new upstream (same change: upstream `d0a1b6abb5` "avcodec/aac/aacdec: compensate the SBR delay" moved
its context; branch `aac-tolerant` merged with upstream `e061d2c014` gives the same patch byte for byte). **Moves `dev`**;
`stable` stays 2.2.7. Rollback = 2.3.0-pre4, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre4)** — full text in `fftools/ptvencoder-changelog.md`:
- **T-579: a hole the audio crosses first is one program event, as when the video crosses first** (owner 2026-12-13: one
  hole, one behaviour). Before, the audio kept the hole alone and the video crossed as a "single-stream step, labels as
  sent": no delay decision, a deep backlog waited the hole out (`[PTV-FQBP]`, then `[PTV-FRAMEQ]` and catch-up cuts). Now
  the video joins the audio's kept hole: `hole kept — J …` + `D a -> b s (… new content ahead of the house …)`.
- Built on the new upstream, which includes `d0a1b6abb5` (HE-AAC SBR delay compensation in the native AAC decoder).

**Verification:**
- Full gate (12 lanes, kit `277fe39`, media-v55 `4e9fd1272c9e`, binary `ptv-2.3.0-pre5cand1` built from exactly this set
  on upstream `e061d2c014`) against the 2.3.0-pre4 gate baseline: 445 runs, 425 PASS, **0 regressions, 0 INVALID**, 5
  "FAIL changed" = 2 PASS with moved numbers (mv-t540/starve, prod-t517/lv_walk400_pause), vt-t578 judged by its new
  one-event rule (PASS), vt-t582 / vt-t584 INVALID in both (their files are only in media-v57).
- Keys on media-v57 (`59d08cd30051`): `vt-t562/bursty` PASS (no lock, 0 SELFHEAL, dup=0 over 715 s); `vt-t578/gap3fast` PASS (one program event, frozen 0 s, lip +1 ms),
  `vt-t582/restartlate` and `vt-t584/restartlate` PASS (frozen/black after the return 0 s).
- T-579 regression set (tests/results/t579/reg-t579b, kit 277fe39): 58 gate keys around holes / steps / audio-first and
  video-first crossings + t578/t582/t584 keys + 7 hold fixtures, all PASS; the new path ran in 6 of them.
- Upstream: strict `git apply` of all eight on upstream master `e061d2c014` (2026-12-13) = the candidate's tree (same
  source diff, 37 files); `make ptvencoder`: `2.3.0-pre5  FFmpeg N-129944-ge061d2c014`, CONFIG_DVB_TELETEXT_ENCODER 1.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre5; Confluence page 349634561 republished).

**Known, open (not in pre5):** T-589 (glo-8 ACE_TV / TOLLY_TV: each video-only forward step ends ~1 h later in a ~2 s
catch-up cut never given back, hs 0 → −19.5 s in 48 h vs −3 / −1 s on the 2.2.5 twins; lip sync +0 ms), T-590 (glo-8
RaceCentral_TV: lip sync +31..+37 ms for hours, 31 % of status lines vs 2 % on the twin), T-583 (sound after a large
program-map jump with labels 26-35 s apart; test construct only), T-577 (NATiV slip creep).
