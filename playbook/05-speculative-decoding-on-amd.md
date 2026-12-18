# 05 · Speculative Decoding on AMD Multi-GPU Rigs

Speculative decoding is **100% lossless** (the target model verifies every draft token against its exact output distribution) and delivers **+40% to +90% decode speedup** on RDNA 4 when configured properly.

## 1. DSpark (`maya-ds4`, DeepSeek-V4.1-Flash)

- **Always enable `DS4_DRAFT_COST=1`:** Tracks the rig's exact empirical ms/row verify curve (`1:19.1 ms | 2:22.4 ms | 3:24.5 ms | 4:27.1 ms | 6:33.0 ms`) and cuts the draft window at the mathematically optimal point. Beat fixed `MAYA_DS4_DSPARK_CUM=0.05`.
- **Enable `DS4_MARKOV_Q8=1`:** Halves DSpark Markov head memory bandwidth while keeping verified tokens 100% lossless.
- **Tune `--suffix-draft` to `10` (not `3` and not `24`):**
  - `--suffix-draft 3` triggers too many false 3-token syntax matches (`self.`, `if (`) that override DSpark and get rejected.
  - `--suffix-draft 24` is too strict and rarely fires.
  - `--suffix-draft 10` fires cleanly on real code repetitions, yielding 75–90% acceptance on 15-token verify windows (~240 tok/s bursts).

## 2. MTP + Prompt Lookup (`maya-nemochonk`, Mistral 5 Nano 95B)

- **Pair sidecar MTP with Heretic uncensored weights:** The official `mtp-NemoChonk-Nano-95B-A7B-Preview-MXFP4.gguf` (3.29 GiB) achieves **72–75% acceptance** on the Heretic trunk with zero impact on uncensored behavior.
- **Keep `--spec-min-p 0.5` (default):** Lowering to `0.2` wasted ~30% more draft time for almost no extra kept tokens.
- **Keep `--parallel 1`:** Setting `--parallel 2` disabled the single-stream MTP fast path (`174.5 → 119.8 tok/s`) with zero batching speedup.

## 3. DFlash2 & Adaptive Drafting (`radiance:2.9.0`, Qwen3.8 / Qwen4)

- On `Qwen3.8-Flash-Next`, **`draft-window: adaptive` (`NSPEC=6`) + `draft-coupling: on` + `draft-hybrid: on`** outperformed `draft-window: fixed` + `draft-suffix: on` + `traversal` on chat while hitting **282.5 tok/s** on `code16k`.
- On `Qwen4-35B-A3B`, `IQ8R-V4` + built-in `DFlash2` (`NSPEC=3`) hit **281.2 tok/s** at x1 and **698.4 total tok/s** at x4.
