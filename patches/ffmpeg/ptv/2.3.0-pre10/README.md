# ptvencoder 2.3.0-pre10

**Pre-release on the 2.3 line = 2.3.0-pre9 + the declared audio layout (`-audio_langs`, T-543 / T-559 audio part) +
T-618.** Source: `adaptive-2.3` @ `de9e3ceaf7` (tag `ptv-2.3.0-pre10`, Gujs/FFmpeg). Eight patches for FFmpeg `master`,
applied in order. `0002`–`0008` are byte-identical to 2.3.0-pre9; `0001` carries the change.
**Moves `dev`**; `stable` stays 2.2.7. Rollback = 2.3.0-pre9, 2.3.0-pre8, or 2.2.7 (`stable`).

**What changes (vs 2.3.0-pre9)**: full text in `fftools/ptvencoder-changelog.md` (section 2.3.0-pre10):
- **New `-audio_langs xxx[,yyy…]`** (wrapper `SV_AUDIO_LANGS`, single input, transcoded audio): one stereo AAC track per
  declared language, in that order, on the language's v2 PID, tagged with the declared language, from the first second,
  whatever the source carries. The PMT never changes with the source. Each track takes its own language (never audio
  description / commentary); else an unclaimed `und` stream (`decl=degraded`), else, only while no declared language is
  in the source, another labelled stream (`decl=mismatch`), else silence on its PID. Its own language takes the track over
  in-process when it appears (no restart). Status token ` decl=…`, `[PTV-DECL]` lines (alarm only). `decl=` in a
  hand-written `-map`, and any other audio map beside `-audio_langs`, are refused. Channels without `-audio_langs` run
  as before.
- **T-618:** audio rules longer than 31 characters were cut on re-bind (every `SV_AUDIO_RULES` mosaic map); now 128.
- **T-427 re-bind** with no stream in the language present goes silent as designed (it could keep a gone stream).
- **Reopen:** a reopen accepted with fewer streams shrinks the timeline; every stream of the open layout is validated
  (was the first 64); a declared SCTE-35 adopted together with a later audio stream keeps its cues; PMT membership list
  128 PIDs (was 32).

**Verification:**
- Full gate (12 lanes, kit `5b54bea`, media-v57 `59d08cd30051`, binary `ptv-2.3.0-pre10cand1` = adaptive-2.3 `de9e3ceaf7` + the same 0002–0008):
  458 runs, 428 PASS; against the 2.3.0-pre9 baseline 0 regressions, 0 INVALID; 6 keys PASS with changed text.
  mv-t540/starve (mosaic, untouched by pre10) read one marker at +40.8 ms (limit 40) on its first run and PASS
  (+33.2 ms, pre9 +31.0) when re-run alone. The gate ran in three parts (lanes lost overnight, then a planned sleep);
  the keys cut off were re-run, every key has exactly one result.
- Keys: t543key (17 cases: late, undfill, handover, reopen, reopenfra, oneund, ad, adlate, twolate, alias, phold, relabel,
  dstpop, fraspa, adgain, reopenund, undlate; they judge which output track carries sound) and t543parse: all PASS. The
  new review keys fail on the first candidate (dstpop / fraspa / adgain / reopenund) and on the build before the late
  `und` fix (undlate).
- Code review: Codex reviewed the merged candidate and every fix round (5 re-reviews, the last CLEAN, no HIGH/MEDIUM);
  Fable reviewed the implementation and the fix range. Residual LOWs filed as T-621.
- Upstream: strict `git apply` of all eight on upstream master `a969c0ca8a` (2026-12-17); `make ptvencoder`: `2.3.0-pre10  FFmpeg N-130108-ga969c0ca8a`.
- Docs audit (`docaudit.py`): VERDICT PASS (guide "Applies to" names 2.3.0-pre10; Confluence page 349634561 republished).

**Known, open (not in pre10):** T-620 (a reopen whose fresh probe orders the streams differently from an adopted stream
can still read as RESHAPED, pre-existing), T-621, T-619, T-614 / T-615 / T-616, T-597 (backlog).
