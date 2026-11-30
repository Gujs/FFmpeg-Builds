# ptvencoder 2.2.4-pre7

**Pre-release (dev) = 2.2.4-pre6 + `-h` and `-log-legend` made complete (T-541). Text only: the code that runs is
2.2.4-pre6's.** Source: `adaptive-2.2` @ `f1d5ceb10f` (tag `ptv-2.2.4-pre7`, Gujs/FFmpeg). Eight patches for FFmpeg
`master`, applied in order. `0002`–`0008` are byte-identical to 2.2.3 / 2.2.4-pre1..pre6; `0001` carries the change. This
sets `dev`; `stable` stays 2.2.3.

**What changes (vs pre6):** only `fftools/ptvencoder_legend.c` (the `-h` and `-log-legend` text), the version and the
changelog.
- **`-h` lists every option.** It named 28 of the 54: now also the source-handling options (`-regulate`, `-start_on`,
  `-slot_wait`, `-wait_input`, `-stall_min`, `-lost_after`, `-reopen_backoff`, `-hold`, `-freeze_max`, `-bars_shift`,
  `-bars_dim_after`, `-fallback_rebind`, `-bind_report`), the audio rules, `-init_hw_device`, `-t`, `-ladder`, `-ar:a:N`,
  `-nostats` / `-hide_banner` and the compatibility options that do nothing.
- **`-log-legend` names every log line:** the PTV_DIAG lines `[PTV-ASTEP]` / `[PTV-AFLOW]`, `[PTV-DOORDBG]`,
  `[PTV-RJTRACE]`, `[PTV-BANK]`, `[PTV-GATE]`, `[PTV-H0]` (seen in the soak-tier logs) and the test-only tags.
- Unchanged: every log line the encoder writes and the compact start-up legend, so sync_check reads exactly the same.

**Why a release:** the owner's rule (2026-11-29): help, legend and the operator guide must match the code at every release.
The operator guide (`analysis/ptvencoder-usage.md`, Confluence page 349634561 v9) is updated to this release.

**Verification:**
- **Docs audit** (kit `tools/docaudit.py`, kit d6066c0): 2.2.4-pre6 FAIL (33 options missing from `-h`, 7 tags from the
  legend) -> 2.2.4-pre7 PASS (every option in `-h`, every log tag in the legend and the guide, the guide names 2.2.4-pre7).
- **Upstream build:** strict `git apply` of all eight on upstream master `bfce5ca571` + `make ptvencoder` there gives
  `2.2.4-pre7  FFmpeg N-...-gbfce5ca571`, CONFIG_DVB_TELETEXT_ENCODER 1 (binary tests/media/bin/ptv-2.2.4-pre7).
- **Smoke** on that binary (kit d6066c0, media-v55, `tests/results/keys-v55-224pre7-upbfc`): 4/4 PASS — `mv-t540 starve` windows <= +13.9 ms, markers <= +29.8; `mv-t536 slide` worst -19.7 ms (264 markers within +-21); `mv01 sync_clean`; `vt-t537n sync_hwflip`; pinchk 4/4.
- **Runtime evidence = 2.2.4-pre6's** (same running code): full 12-lane gate 438 runs, 436 PASS + the 2 SCTE-35 KNOWN,
  0 regressions vs pre5 (`tests/results/gate-224pre6`); soak tier 101 channels, ~15 h at publish time, 0 unexpected exits,
  0 sync_check restarts, every reading > 25 ms a source event back in sync on the next reading.

**Known, open:** T-538, T-539, T-504 damage-era 2:1 part, a film lip-sync judge (as pre6).

**Rollout:** replaces pre6 on the soak tier when convenient (nothing to watch beyond pre6's list: the text change does not
run). Candidate for 2.2.4 once pre6's 24 h soak passes.

**Rollback:** 2.2.4-pre6, or 2.2.3 (`stable`).
