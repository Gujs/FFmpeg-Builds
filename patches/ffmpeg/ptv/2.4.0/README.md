# ptvencoder 2.4.0

**Release (stable), the first of the 2.4 line = 2.4.0-pre5, the same running code**: only the version define and the
changelog differ. Source: `adaptive-2.4` @ `187c5c34cf` (tag `ptv-2.4.0`, Gujs/FFmpeg). Eight patches for FFmpeg `master`,
applied in order; `0002`-`0008` are byte-identical to 2.4.0-pre5. **Moves `dev` and `stable`.** Rollback = 2.3.0.

**What changes (vs 2.3.0)**: full text in `fftools/ptvencoder-changelog.md`:
- **the audio frame sync is the default** (T-643): every sound at its own place, one fixed delay for picture and sound; what
  comes too late is dropped, a hole is silent. `PTV_AFS=0` = the classic path of 2.3
- **it ends the sound that drifts seconds late with `lipsync=` at 0** (T-712; 2.2.x, 2.3.0 and `PTV_AFS=0` have it): a source
  whose sound labels step back and return in parts had its sound moved by that amount every time. Measured on production:
  0.2 to about 4 s on eight channels, two of them cleared by a restart until it builds up again
- the sound follows an ad clip that comes on other PIDs and is back with the picture (T-691)
- a lasting step of the sound's labels is answered on real sources (T-686); a short repeat is no relabel (T-655); mosaic slots
  with late or silent sound (T-683, T-685)
- `lipsync=` right after a step and on slow sources (T-681, T-674, T-690)

**Verification:**
- **Soak of 2.4.0-pre5** (sandbox, 123 channels, 24 h, 2026-12-28..29): no crash, no core file, no self-heal, memory steady;
  1 restart (a source back after 3 min one stream short: the designed exit 4). 60 of about 1 million status lines beyond
  +-25 ms, at most 3 in a row. Against the same-source production twins: Old_West_TV 23 / 205 lines beyond +-25 ms, NATiV
  0 / 86, Western_Bound_Int 31 / 1733 lines without a reading (240 video moves, the sound followed).
  `tests/results/sandbox-2.4.0-pre5/p5h24/`.
- **Output measured by content** (sound against the source's own): NATiV, Western_Bound, Western_Bound_Int 0 ms, Golf_Network
  +2 ms, RaceCentral +7 ms (one window). No usable reading on Old_West_TV, SportsTV_Plus, WildTV, Unique_TV.
- **2.4.0-pre5 gate:** 568 runs, 568 PASS; no new full gate for this version-only change.
- **On this source** (upstream `d54a7f7220`): 82 related keys (ad clips on other PIDs, returning labels, late sound, captions, jumps,
  video switches, production filter graph, mosaics) PASS. `tests/results/rel-240/`,
  `rel-240b/`. `mv02/sync_gap_20` ran twice: in the first run the Mac's temp folder was wiped while the content judge used it (no
  frames read; sync, structure and mosaic judges PASS on the same output); the repeat PASS.
  On the published upstream (one commit later): 12 keys, 12 PASS (`rel-240u/`).
- **T-712:** kit key `vt-t659/relabelback`: 2.3.0 sound +600 ms late with `lipsync=+0ms` (`tests/results/t712/`), PASS here.
- **Upstream build:** strict `git apply` of all eight + `make ptvencoder` on upstream master `6c81307cf5` (2026-12-29):
  `2.4.0  FFmpeg N-131093-g6c81307cf5`. The upstream changes since pre5's build were read; none changes our output (`6c81307cf5`
  repairs the H.264 AFD field, which the encoder does not read). docaudit VERDICT PASS (2.4.0).

**Not tested:** NVENC/CUDA with this upstream (the soak ran pre5 on NVENC, built on an earlier upstream).

**Known, open:** a mosaic slot can stay on bars after an outage when a read timeout falls into the reopen that succeeds (T-708, in
2.3.0 too; fixed in 2.4.1; a restart clears it); `lipsync=` can read `--` for hours with the sound in sync (T-668); T-692, T-693.
