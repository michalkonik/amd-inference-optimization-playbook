# Case: DeepSeek-V4.1-Flash-1214 (748B MoE, 4× R9700)

- **Model:** `AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF` (`IQ1_M` 7 shards = 114 GiB weights + 103 GiB `IQ4_NL` lazy-read Engram + 8.0 GiB `DSpark` drafter = 224 GB on disk)
- **Tags:** `#rdna4` `#rocm` `#tp4` `#moe` `#speculative` `#dspark` `#vram-gtt` `#psu` `#am5`
- **Goal:** Push a 748B frontier MoE past **100–120+ tok/s** on 4× 32 GB AMD GPUs (128 GB VRAM) without lowering GPU power caps or sacrificing quality.

## Optimization Progression

| Step | Engine & Config | `chat x1` | `code16k x1` | `code16k` Cold TTFT | Key Takeaway |
|---|---|---:|---:|---:|---|
| 0 | `llama.cpp` `77ea610` **Vulkan** (4-GPU layer split) | 21.1 | 23.5 | — | Vulkan is 2.7× slower than ROCm on `IQ1_M` MoE |
| 1 | `llama.cpp` `77ea610` **ROCm** (`gfx1201`, layer split + DSpark `n-max 5` + `ngram-mod`, `-ncmoed 99`) | 37.5 | 57.6 | 25.90 s (`443 pp/s`) | Layer split uses only 1 GPU at a time; `--split-mode tensor` hits upstream CPU spin-hang on `deepseek41` `IQ1_M` |
| 2 | Project Maya `maya-ds4` (`gfx1201`), **`--tp 2`** (`--gpus 0,2,1,3`, 2×TP2 stages, `DS4_AR2=2`, `DS4_AR2_DECODE=2`, `DS4_DRAFT_COST=1`) | 72.8–74.5 | 63.6–78.4 | 21.68 s (`529 pp/s`) | 2× speedup over `llama.cpp`; max 2 GPUs active at once (ultra PSU-safe) |
| 3 | Project Maya `maya-ds4`, **`--tp 4`** (`MAYA_DS4_TP_GGUF_UNEVEN=1`, `DS4_AR_F16=1`, `DS4_MOE_LATE_PART=1`, `DS4_DRAFT_COST=1`, `DS4_AR_HOST=4`) | 87.0–95.0 | 99.8–124.1 | 14.38 s (`798 pp/s`) | Crossed 100 tok/s, **but** `DS4_AR_HOST=4` (16 CPU threads) + 4096-chunk 4-GPU prefill tripped PSU OCP |
| 4 | **Final Production TP=4** + OS tuning (`iommu=pt`, `performance` gov) + `1350 MHz` MCLK / `-40 mV` UV + `--reserve-mib 768` + `--prefill-chunk 2048` + `DS4_RING_MB=128` + `DS4_ROUTE_FUSE=2` + `DS4_LATE_POST=1` + `DS4_MARKOV_Q8=1` + `DS4_PROMPT_FAST=1` + `--suffix-draft 10` (removed `DS4_AR_HOST=4`) | **93.9–101.1** | **110.9–123.3** (peak **130.6**) | **14.77 s** (`777 pp/s`) | **+340% over Vulkan, +170% over `llama.cpp` ROCm**, 99.9–100% VRAM expert hit, `<100 MB` GTT, **100% PSU-safe at full 250 W/card** (`1,005 W` peak) |

## What Made the Biggest Difference

1. **Engine switch (`llama.cpp` → Project Maya `maya-ds4`):** True uneven tensor-parallel (`MAYA_DS4_TP_GGUF_UNEVEN=1` splits `n_ff=2304` in 256-value blocks across 4 GPUs) + native `IQ1_M` HIP kernels + learned `expert-profile.bin` giving **99.9–100.0% VRAM expert cache hit** (`0.0–0.1%` CPU lane).
2. **Eliminating silent GTT eviction:** At `--reserve-mib 384`, `code16k` KV/scratch pushed GPU 1 into **2.4 GB of GTT spillover** over PCIe x4, collapsing decode to `34–51 tok/s`. Raising `--reserve-mib 768` + shrinking prompt ring (`DS4_RING_MB=128` vs 400 MB default) freed ~1.1 GB VRAM and eliminated GTT eviction while keeping ~95% of experts in VRAM.
3. **Keeping `DS4_DRAFT_COST=1`:** Dynamically sizes DSpark's verify window from the rig's measured ms/row curve (`1:19.1 ms | 2:22.4 ms | 3:24.5 ms | 4:27.1 ms | 6:33.0 ms`). Beat fixed `MAYA_DS4_DSPARK_CUM=0.05`.
4. **PSU safety without lowering GPU power caps:** Removing `DS4_AR_HOST=4` (which saturated all 16 CPU threads concurrently with 4×250 W GPUs) and setting `--prefill-chunk 2048` kept peak 4-GPU draw at `1,005 W` with zero trips.

## What Did NOT Help (Rolled Back)

- **Uncached HIP P2P (`DS4_AR_P2P=2` via `hipDeviceMallocUncached`):** Eliminated the upstream AMD hang (#809) and ran cleanly, but was **15–28% slower** than host-mapped DDR5-5200 RAM on AM5 (`80.8–91.8` vs `110.9–130.6 tok/s`, prefill `549` vs `777 pp/s`).
- **`DS4_ATTN_WMMA_DEC=2` & `DS4_X_EARLY=1`:** Hurt `code16k` decode on `gfx1201`.
- **`DS4_IQ_PERSIST=1`:** Caused +10% wave-scheduling jitter on 64-CU R9700 (designed for ≤60 CUs).
- **`--suffix-draft 3`:** Triggered too many false 3-token prompt-lookup matches on Python code; `--suffix-draft 10` hit the sweet spot.

## Final Production Config

```json
{
  "exe": "/home/mkoniu/project-maya/build-gfx1201/maya-ds4",
  "args": [
    "--pack", "<model>/maya-ds4",
    "--gpus", "0,2,1,3", "--tp", "4",
    "--reserve-mib", "768", "--max-context", "32768",
    "--prefill-chunk", "2048",
    "--dspark", "on", "--dspark-conf", "0.10", "--suffix-draft", "10"
  ],
  "env": {
    "HIP_VISIBLE_DEVICES": "0,1,2,3",
    "HIP_FORCE_DEV_KERNARG": "1",
    "MAYA_DS4_TP_GGUF_UNEVEN": "1",
    "MAYA_DS4_ARENA_THP": "1",
    "DS4_RING_MB": "128",
    "DS4_AR_F16": "1",
    "DS4_MOE_LATE_PART": "1",
    "DS4_LATE_POST": "1",
    "DS4_ROUTE_FUSE": "2",
    "DS4_MARKOV_Q8": "1",
    "DS4_DRAFT_COST": "1",
    "DS4_PROMPT_FAST": "1"
  }
}
```
