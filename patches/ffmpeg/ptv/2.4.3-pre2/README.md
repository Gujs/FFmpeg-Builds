# ptvencoder 2.4.3-pre2

**= 2.4.3-pre1 + a source that sends only its tables is waited for (T-746).**
Source: `adaptive-2.4.3` @ `e5726ce9f9` (tag `ptv-2.4.3-pre2`, Gujs/FFmpeg). Nine patches for FFmpeg `master`, applied in order.
`0001` carries the change; `0002`-`0009` are byte-identical to 2.4.3-pre1. Moves `dev`; `stable` stays 2.4.2. Rollback = 2.4.2.

**What changes (vs 2.4.3-pre1):**
- **T-746** (side effect of T-702) A start on a source that sends its tables but no picture and no sound exited after 300 s ("packets flowing
  but no usable video"), again and again until the picture came (REDE_GOSPEL on the sandbox, 2027-01-01). Such a source counts as absent, as in
  2.4.2: the start waits. Picture packets that cannot be used (scrambled, damaged) still end it after 300 s.

**What comes with FFmpeg master of 2027-01-02** (against 2.4.3-pre1's `8283f1cbc9`): the raw-TS reader, G.726, SBC, a LoongArch fix and
FFmpeg's own tests; nothing our channels use.

**Verification** (this binary, on this upstream commit):
- T-746: tables only for 420 s, then picture and sound: 2.4.3-pre1 exits at 300 s, this version goes live 25 s after the picture comes, sound at 0 ms.
  A scrambled picture: exit after 323 s, as before. The seven T-702 cases PASS.
- 75 gate keys for outages, returning sources, table changes, mosaics, bursty and clean sources: 75 PASS, 0 regressions against 2.4.3-pre1.
  The full gate (604/604) was run on 2.4.3-pre1, not repeated.
- Strict `git apply` of all nine + build on macOS and Linux on upstream master `483ff23a6e`. docaudit PASS. Code review: Codex, three rounds.
- 2.4.3-pre1 on the sandbox (124 channels): every measurable programme within 25 ms, no crashes; no 24 h soak of it (owner).

**Not tested:** this binary on NVENC/CUDA and on real channels: the sandbox does that.
