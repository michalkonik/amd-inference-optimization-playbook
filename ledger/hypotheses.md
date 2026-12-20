# Hypothesis Ledger

Every optimization idea tested on the 4× AMD Radeon AI PRO R9700 (`gfx1201`, RDNA 4, AM5 Ryzen 7 9700X, 128 GB DDR5-5200) rig, with verdict, exact measured numbers, why it behaved that way, and when to revisit.

Filter by tag: `grep "#p2p" ledger/hypotheses.md`

---

## H-01 · OS Kernel Flags (`iommu=pt pcie_aspm=off amdgpu.runpm=0`) + CPU `performance` Governor
- **Tags:** `#rdna4` `#os` `#kernel` `#pcie` `#am5`
- **Verdict:** **CONFIRMED**
- **Measurement:** Combined with `1350 MHz` MCLK / `-40 mV` UV, `Qwen3.8` `code16k x1` rose `260.9 → 282.5 tok/s` (+8.3%), `code16k x2` `392.5 → 446.7` (+13.8%); `DeepSeek-V4.1` TP=4 `chat x1` rose `95.0 → 101.1 tok/s`.
- **Why:** Eliminates AMD-Vi IOMMU page-table translation on multi-GPU DMA, prevents PCIe ASPM L0s/L1 wakeup latency between short kernels, and keeps Zen 5 boost clocks pinned for host-side routing and all-reduce dispatch.
- **Revisit when:** Never — baseline hygiene for any dedicated Linux AMD inference rig.

## H-02 · R9700 GDDR6 OverDrive `OD_MCLK=1350 MHz` + `VDDGFX_OFFSET=-40 mV`
- **Tags:** `#rdna4` `#overdrive` `#bandwidth` `#undervolt`
- **Verdict:** **CONFIRMED (up to 1350 MHz)** / **REJECTED (≥ 1400 MHz on multi-card)**
- **Measurement:** Deterministic 1 GiB HIP copy + bit-exact verify on GPU 0: `1259 MHz = 545.5 GB/s`, `1350 MHz = 584.7 GB/s` (+7.2%, `bit_errs=0` on all 4 cards), `1450 MHz = 628.7 GB/s`. On GPU 1, `1400 MHz` dropped to `577.9 GB/s` (silent GDDR6 ECC retries) and `1425–1450 MHz` hung the host. `-40 mV` UV lifted sustained SCLK inside the 250 W cap with 70°C hotspot.
- **Why:** Decode is memory-bandwidth bound; GDDR6 ECC silently retries errored bursts past a card's timing margin before crashing. Always sweep all cards with a bit-exact verifier.
- **Revisit when:** Different GPU silicon or per-card MCLK tuning.

## H-03 · PCIe P2P All-Reduce on AM5 Consumer Root Complex (`DS4_AR_P2P=2`, `MAYA_NC_AR_P2P=1`)
- **Tags:** `#rdna4` `#rocm` `#p2p` `#tp4` `#am5`
- **Verdict:** **REJECTED (on AM5 consumer root complex)**
- **Measurement:** Patched `maya-ds4` `p2p_place()` to use `hipExtMallocWithFlags(..., hipDeviceMallocUncached)` (fixing upstream #809 AMD L2 spin-flag hang). Ran cleanly across all 4× R9700s (`426.1 MB` in GPU 0), but was slower than host-mapped DDR5-5200 RAM: `DeepSeek-V4.1` `code16k` `80.8–91.8` vs `110.9–130.6 tok/s`, prefill `549` vs `777 pp/s`. Same on `maya-nemochonk`: `P2P-f16` `142.3 / 164.1` (`848 pp/s`) vs `host-AR-f16` `159.7 / 174.5` (`1,108 pp/s`).
- **Why:** Consumer AM5 boards have no PCIe switch; GPU-to-GPU traffic bounces through the CPU IOD anyway, and uncached BAR0 writes contend on GPU 0. Host-mapped DDR5 RAM is a single hop from every GPU.
- **Revisit when:** Moving to a motherboard with a PCIe Gen5 switch (PLX/Broadcom) or Threadripper/EPYC server board with true direct P2P routing.

## H-04 · Dual-x8 Pairing (`GPUS=0,2`) vs Mixed x8+x4 (`GPUS=0,1`) for TP=2
- **Tags:** `#rdna4` `#pcie` `#tp2` `#radiance`
- **Verdict:** **CONFIRMED**
- **Measurement:** `Qwen3.8-Flash-Next` (`radiance:2.9.0`): `code16k` cold TTFT dropped `2.15 s → 1.60 s` (-25.6%), `chat x2` peak jumped `323.2 → 378.6 tok/s` (+17%), `code16k x2` `342.0 → 392.5` (+14.8%).
- **Why:** TP=2 all-reduce speed is bounded by the slowest PCIe link in the pair (`14.4 GB/s` on x4 vs `28.5 GB/s` on x8).
- **Revisit when:** All slots are uniform width.

## H-05 · `maya-ds4` TP=4 vs `llama.cpp` ROCm / Vulkan on DeepSeek-V4.1 `IQ1_M`
- **Tags:** `#rdna4` `#rocm` `#vulkan` `#tp4` `#moe`
- **Verdict:** **CONFIRMED**
- **Measurement:** `llama.cpp` Vulkan `21–23 tok/s` → `llama.cpp` ROCm layer split `37.5 / 57.6 tok/s` → `maya-ds4` TP=2 `74 / 78 tok/s` → `maya-ds4` TP=4 **`94–101 / 111–131 tok/s`**.
- **Why:** `llama.cpp` layer split activates 1 GPU at a time and `--split-mode tensor` spin-hangs on `deepseek41` `IQ1_M`; `maya-ds4` executes true uneven TP=4 (`MAYA_DS4_TP_GGUF_UNEVEN=1`) across all 4 cards with 99.9–100% VRAM expert cache hit.
- **Revisit when:** Upstream `llama.cpp` fixes `deepseek41` tensor-split hang and adds fused `IQ1_M` RDNA 4 kernels.

## H-06 · `--reserve-mib 768` + `DS4_RING_MB=128` to Prevent Silent GTT Eviction
- **Tags:** `#rdna4` `#vram-gtt` `#rocm` `#tp4`
- **Verdict:** **CONFIRMED**
- **Measurement:** At `--reserve-mib 384`, `code16k` evicted **2,397 MB** on GPU 1 to PCIe x4 GTT, collapsing decode from `130` to `34–51 tok/s`. Raising `--reserve-mib 768` + `DS4_RING_MB=128` kept `USED_GTT < 100 MB` on all 4 cards and restored `111–130.6 tok/s`.
- **Why:** `amdgpu` silently spills excess allocations over PCIe into system RAM (GTT) instead of throwing OOM. Always check `amd-smi metric -m` for `USED_GTT`.
- **Revisit when:** Never — mandatory check whenever VRAM utilization exceeds 95%.

## H-07 · Removing `DS4_AR_HOST=4` + `--prefill-chunk 2048` for PSU Safety at Full 250 W/Card
- **Tags:** `#psu` `#tp4` `#rocm`
- **Verdict:** **CONFIRMED**
- **Measurement:** `DS4_AR_HOST=4` (16 CPU threads at 100%) + `4096`-token 4-GPU dense prefill tripped PSU OCP at 250 W/card. Removing `DS4_AR_HOST=4` and setting `--prefill-chunk 2048` held peak 4-GPU draw to `1,005 W` across repeated `code16k` runs with zero trips and zero decode penalty.
- **Why:** Decode draws ~110–225 W/card; only simultaneous 4-GPU large-chunk dense prefill + 100% 16-thread CPU all-reduce triggers OCP transients.
- **Revisit when:** Upgrading to a 1600 W+ PSU.

## H-08 · `DS4_DRAFT_COST=1` vs Fixed `MAYA_DS4_DSPARK_CUM=0.05`
- **Tags:** `#speculative` `#dspark` `#rocm`
- **Verdict:** **CONFIRMED (`DS4_DRAFT_COST=1` wins)**
- **Measurement:** `DS4_DRAFT_COST=1` achieved `106–130 tok/s` (`70–75%` accept) vs `MAYA_DS4_DSPARK_CUM=0.05` (`51–61%` accept, +35% rows/window for only +4.8% kept tokens).
- **Why:** Cost-aware window sizing uses the rig's live empirical ms/row table to stop drafting exactly where marginal verify cost exceeds expected accepted tokens.
- **Revisit when:** Drafter accuracy changes significantly.

## H-09 · `DS4_ROUTE_FUSE=2` + `DS4_LATE_POST=1` + `DS4_MARKOV_Q8=1` + `DS4_PROMPT_FAST=1`
- **Tags:** `#rdna4` `#rocm` `#tp4` `#speculative`
- **Verdict:** **CONFIRMED**
- **Measurement:** Lifted `DeepSeek-V4.1` TP=4 from `86.8–91.5 / 100.5–106.0` to **`93.9–101.1 / 110.9–130.6 tok/s`** (all bit-exact startup self-checks passed; `DS4_MARKOV_Q8=1` preserves exact verified output distribution).
- **Why:** Cuts kernel launch overhead per layer and halves DSpark Markov head bandwidth.
- **Revisit when:** Newer Project Maya releases enable these by default on HIP.

## H-10 · `DS4_IQ_PERSIST=1`, `DS4_ATTN_WMMA_DEC=2`, `DS4_X_EARLY=1` on 64-CU R9700
- **Tags:** `#rdna4` `#rocm` `#tp4`
- **Verdict:** **REJECTED**
- **Measurement:** `DS4_IQ_PERSIST=1` added +10% wave-scheduling jitter on `chat` reps 1–2 (`18.7 → 20.3 ms/row`). `DS4_ATTN_WMMA_DEC=2` + `DS4_X_EARLY=1` regressed `code16k` decode.
- **Why:** Persistent grids are tuned for ≤60 CU AMD GPUs (R9700 has 64 CUs); `DS4_X_EARLY` copies every row's `x` to host even when CPU lane is 0.0%.
- **Revisit when:** Upstream RDNA 4 kernel tuning updates.

## H-11 · `maya-nemochonk` 4-GPU TP=4 vs 2-GPU Dual-x8 TP=2 on Mistral 5 Nano 95B
- **Tags:** `#rdna4` `#rocm` `#tp4` `#tp2` `#mxfp4` `#hip-graph`
- **Verdict:** **CONFIRMED (TP=4 wins for max speed; TP=2 wins for co-running)**
- **Measurement:** TP=2 (`0,2`): `7.4 s` load, `121.5–130.3 chat` / `127.7–129.3 code16k`. TP=4 (`0,2,1,3`, `host-AR-f16`, `MAYA_NC_PREFILL_AR_I8=1`): `18 s` load, **`147.8–159.4 chat`** (+23%) / **`155.1–165.3 code16k`** (peak **174.5**, +35%), `1,100 pp/s` prefill, `262k` ctx in `5.48 GiB` Q8 KV.
- **Why:** 6.7B active MoE params are memory-bandwidth bound; 4× R9700 doubles aggregate VRAM bandwidth (`~2,340 GB/s`) while HIP Graph capture keeps launch overhead minimal.
- **Revisit when:** Never — clear Pareto frontier.

## H-12 · `--parallel 2` on `maya-nemochonk` TP=4
- **Tags:** `#rocm` `#speculative` `#mtp`
- **Verdict:** **REJECTED**
- **Measurement:** `--parallel 2` dropped `code16k x1` from `165–174.5` to `119.4–119.8 tok/s` (-31%) and yielded only `118.8 tok/s` total at `conc 2`.
- **Why:** Disables the single-stream MTP speculative fast path without batching throughput gain.
- **Revisit when:** Project Maya adds batched MTP verification for `maya-nemochonk`.

## H-13 · Radiance `WIRE=wht6` (Lossy All-Reduce) vs `WIRE=exact` on Dual-x8
- **Tags:** `#rdna4` `#radiance` `#tp2`
- **Verdict:** **REJECTED**
- **Measurement:** `WIRE=wht6` measured `191.9–202.6 chat` / `232.8–245.2 code16k` vs `WIRE=exact` `199.2–222.7 chat` / `241.8–260.9 code16k`.
- **Why:** On dual PCIe Gen5 x8 (`28.5 GB/s`), WHT transform overhead outweighs wire compression savings while degrading output fidelity.
- **Revisit when:** Running TP=2 over PCIe Gen3 x4 or Gen4 x4 links.

## H-14 · Vulkan vs HIP Device Index Mismatch (`GGML_VK_VISIBLE_DEVICES`)
- **Tags:** `#vulkan` `#igpu-trap` `#llamacpp`
- **Verdict:** **CONFIRMED (Critical Bug Fix)**
- **Measurement:** `GGML_VK_VISIBLE_DEVICES=3,4` put half of `gemma-4-26b-a4b-pool` on `VK4` (Ryzen iGPU) → `10 tok/s`, 36 s load. Fixing to `0,3` (= HIP `1,3`) jumped to **`100 tok/s` (10×)** and 9 s load.
- **Why:** Vulkan RADV enumerates PCIe devices in a different order than ROCm/HIP. Always map by PCIe bus ID.
- **Revisit when:** After any BIOS change or physical GPU move.

## H-15 · `DS4_INDEX_TC_GFX12=1` (RDNA 4 WMMA Indexer) + 256k FP4 KV Scaling on `maya-ds4`
- **Tags:** `#rdna4` `#rocm` `#tp4` `#wmma` `#long-context` `#kv-cache`
- **Verdict:** **CONFIRMED (Keep both)**
- **Measurement:** On 4× R9700 (`gfx1201`, vendor sampling, `bench.py --n 1`):
  - Raising `--max-context` from `65536` → **`262144`** (4× context) grew KV cache from `15.0` → **`58.1 MiB/GPU`** (+43 MiB/GPU), kept `0 MB` GTT spillover, `14,191 / 15,360` experts in VRAM, and identical `45 s` load (`chat x1` `92.3 → 90.4`, `code16k x1` `104.8 → 108.9 tok/s`, prefill `793 → 728 pp/s`).
  - Enabling **`DS4_INDEX_TC_GFX12=1`** on top of 256k lifted `chat x1` `90.4 → 97.5 tok/s` (**+7.9%**), `code16k x1` `108.9 → 123.4 tok/s` (**+13.3%**), and 11.5k-token prefill `728 → 800 pp/s` (**+9.9%**), beating even the 64k baseline while providing 256k context.
- **Why:** DeepSeek-V4.1 shares FP4 compressed KV across only 4 source layers (`2, 8, 14, 20`), making context scaling nearly free in VRAM. On RDNA 4 (`gfx1201`), the WMMA indexer path is opt-in (`DS4_INDEX_TC_GFX12=1`) rather than enabled by default (unlike RDNA 3), so leaving it unset falls back to the slower portable kernel.
- **Revisit when:** Upstream Project Maya enables `DS4_INDEX_TC_GFX12` by default on `gfx12` or if testing 512k–1M context.
