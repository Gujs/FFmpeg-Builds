# ptvencoder 2.3.0-pre11

**Pre-release on the 2.3 line = 2.3.0-pre10 + a reopen that finds the streams in another order (T-620) + the source-rate
warning (T-624) + declared-audio fixes (T-621, T-626).** Source: `adaptive-2.3` @ `17eab7756a` (tag `ptv-2.3.0-pre11`,
Gujs/FFmpeg). Eight patches for FFmpeg `master`, applied in order. `0002`–`0008` are byte-identical to 2.3.0-pre10;
`0001` carries the change. **Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre10, 2.3.0-pre9, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre10)**: full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre11):
- **T-620:** a single input's reopen matches the open layout by PID (an audio taken over by T-484 on the PID it rides,
  then on its own), then by type in order. A stream born after the start (a PMT update) comes back at another index on a
  fresh probe; when it sorted before the SCTE-35 PID this read as RESHAPED → exit 4, 25-40 s dark. Now only the streams
  the output reads are judged (language, video codec, time base, a copy's codec, an audio on another PID gaining no role
  such as description); every per-stream state moves with its stream; a new audio in the kept range joins the program
  clock fresh. The same layout at the same indices is judged exactly as before. `[PTV-SRC] in0 came back with its streams
  in another order … — matched by PID, resumed in-process`. Kill switch `PTV_NO_REOPEN_PIDMATCH=1`.
- Also on the unchanged layout: a copied stream back with another codec is RESHAPED (was: carried on); the T-484 audio
  take-over requires no gained role and prefers an exact one.
- **T-624:** `[PTV-RATE]` WARNING at start when the source rate (no `-r`) is no standard broadcast rate — behaviour
  unchanged; the fix is the channel's configured rate (`SV_FPS`).
- **T-621 / T-626:** `decl=` refusal only for real rules; no new declared binding while the followed program is
  re-acquired (≤ 4 s); a fill promoted first; declared tracks take only streams of the followed program (also at start);
  SCTE-35 adoption under the copy lock.

**Verification:**
- Full gate (12 lanes, kit `1f38737`, media-v57 `59d08cd30051`, binary `ptv-2.3.0-pre11cand7` = adaptive-2.3 `17eab7756a`
  + the same 0002–0008): 458 runs, 428 PASS; against the 2.3.0-pre10 baseline 0 regressions, 0 INVALID; 5 keys PASS with
  changed text (the same profile as pre10).
- Keys (keys-t620-r12, candidate 6 = the release code minus a legend text change): 29/29 PASS — reorder, reorder2,
  reordlang, reordmove (T-620; reorder RESHAPED on pre10, reordmove silent on the first T-620 build), the reopen fixtures
  reshaped / renumber / epg_return / pmt_add / pmt_remove, and all 20 t543key cases (incl. horeopen: exit 4 on pre10).
  T-621/T-626 keys svc / promo / late / reopen / parse PASS (keys-t621-r7).
- Code review: Codex per fix and on the merged candidate (5 re-check rounds, the last PASS with no findings); Fable on the
  T-620 design, the implementation, the candidate and the final fix range (PASS). Accepted limits and missing keys for
  the review fixes: T-629.
- Upstream: strict `git apply` of all eight on upstream master `db69d6d3cb` (2026-12-18); `make ptvencoder`:
  `2.3.0-pre11  FFmpeg N-130127-gdb69d6d3cb`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre11; Confluence page 349634561 republished).

**Known, open (not in pre11):** T-629 (keys for the review fixes, two accepted role limits), T-628 (mosaic slot after a
video take-over, by code reading), T-627, T-622 / T-623, T-625, T-619, T-597 (backlog).
