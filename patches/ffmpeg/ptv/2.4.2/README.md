# ptvencoder 2.4.2

**Release (stable) = 2.4.2-pre4, the same running code**: only the version define and the changelog differ. Source: `adaptive-2.4.2` @
`2675ca6b07` (tag `ptv-2.4.2`, Gujs/FFmpeg). NINE patches for FFmpeg `master`, applied in order; `0002`-`0009` are byte-identical to
2.4.2-pre4. **Moves `dev` and `stable`.** Rollback = 2.4.0. 2.4.1 was never released; what its pre-releases brought is in here.

**What changes (vs 2.4.0)**: full text in `fftools/ptvencoder-changelog.md`:
- better pictures at the same bitrate: NVENC is told the GOP length it gets (T-714; A16: +0.7 / +0.8 dB single channels, +3.3 dB a 2x2 mosaic)
- the sound after an ad break on other PIDs is back with the programme, also without ffprobe (T-725; patch 0009 is new)
- a start without ffprobe, and without a source (opt-in in the launcher, per channel; T-506, T-554)
- the loudness filter measures the last 20 minutes of audible sound instead of the whole run (T-715) and needs less CPU (T-721)
- far fewer repeated pictures on a source whose time stamps run slow (T-713); copied AC-3 without a hole after an outage (T-722)
- `lipsync=--` ends when the sound is back at its place (T-668); a mosaic slot no longer stays on bars when a read timeout falls into
  the reopen that succeeds (T-708)

**Verification:**
- **Soak of 2.4.2-pre4** (sandbox, 124 channels, NVENC, 24 h, 2026-12-31..2027-01-01): no crash, no core file, no self-heal, memory steady; one
  restart (a source back after 170 s without its language tag: the designed exit 4, T-736). Content measured on 145 sound tracks: all
  measurable ones in step except one (T-735 below). Western_Bound_Int: longest silence at an ad break 3.9 s in 132 (2.4.0: about 2 minutes).
  `tests/results/sandbox-2.4.2-pre4/h24/`.
- **Full gate** of this source on upstream `76128e4db0`: 604 runs, 604 PASS, 0 regressions. `tests/results/gate-242rc/`.
- **On the published upstream** `0b184efe5a` (12 commits later; they change how damaged H.264 pictures are concealed): every gate test with damaged video, 113 runs, 113 PASS, 0 regressions. `tests/results/rel-242r/`.
- Strict `git apply` of all nine + build on macOS and Linux on that upstream: `2.4.2  FFmpeg N-131251-g0b184efe5a`. docaudit VERDICT PASS (2.4.2).

**Not tested:** NVENC/CUDA with this upstream (the soak ran pre4 on NVENC, built on an earlier upstream).

**Known, open:**
- T-735 (in every version since 2.2.1): a source that loses sound at the moment its time stamps step back by less than 1 s can leave the sound
  up to 0.5 s EARLY until a restart, while `lipsync=` reads in sync. 11 such lines in two weeks of fleet logs, 8 of them one channel. Fixed first in 2.4.3.
- A mosaic slot whose source comes back from an outage with other streams can stay on bars until a restart (T-710, T-707; fixed in 2.4.3).
- A heavily damaged source can read `lipsync=--` for hours with the output in sync (T-734).
