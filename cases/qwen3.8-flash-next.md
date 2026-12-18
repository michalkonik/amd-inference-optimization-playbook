# Case: Qwen3.8-Flash-Next (2× R9700 Dual-x8, Radiance 2.9.0)

- **Model:** `StillDeadcode/qwen3.8-next-flash-uncensored-iqr-v4` (`qwen3.8-next-flash-uncensored-iqr-v4.rad`, 113.3 GiB)
- **Engine:** `stilldeadcode/radiance:2.9.0` (ROCm `gfx1201`)
- **Tags:** `#rdna4` `#rocm` `#radiance` `#tp2` `#pcie` `#speculative` `#overdrive` `#co-run`

## Optimization Progression

| Step | Config | `chat x1` | `code16k x1` | `code16k` Cold TTFT | `chat x2` total | `code16k x2` total | RAM |
|---|---|---:|---:|---:|---:|---:|---:|
| 0 | Baseline `radiance:1.13.0` (`fp8-iq4r-moe.rad`, `GPUS=0,1`, `KVDT=bf16`, `HOSTPOOL=8192`) | 148.7–161.8 | 174.8–198.3 | 2.25 s | 249.1–269.0 | 300.7–327.6 | 70.6 GiB |
| 1 | `radiance:2.9.0` (`iqr-v4.rad`, `GPUS=0,1` x8+x4, `WIRE=exact`, `KVDT=i8`, `HOSTPOOL=12288`, `NSPEC=4`) | 189.7–220.8 | 233.6–252.4 | 2.15 s | 322.9–323.2 | 302.1–342.0 | 66.6 GiB |
| 2 | Moved to **dual-x8 `GPUS=0,2`** + `draft-window: adaptive` (max 6) + `draft-hybrid: on` + `prefill-span: 4` + `max-num-batched-tokens: 8192` + `queue-reserve: 2` | 199.2–222.7 | 241.8–260.9 | 1.60 s (`7,216 pp/s`) | **315.5–378.6** | 310.9–392.5 | 66.6 GiB |
| 3 | **Final + OS tuning (`iommu=pt`, `pcie_aspm=off`, `performance` gov) + `OD_MCLK=1350 MHz` / `-40 mV` UV** | **208.2–225.7** (+39.5%) | **229.9–282.5** (+42.5%) | **1.57 s** (`7,336 pp/s`) | 322.2–351.2 | **357.7–446.7** (+36.4%) | **66.6 GiB** |

## Key Findings

1. **Dual PCIe Gen5 x8 (`GPUS=0,2`) vs x8+x4 (`GPUS=0,1`):** Moving off the x4 slot cut `code16k` cold TTFT by **-25.6%** (`2.15 s → 1.60 s`) and lifted `chat x2` peak throughput by **+17%**. It also frees `GPUS=1,3` so a second model (`qwen4-35b-a3b-uncensored` or `gemma-4-26b-a4b-pool`) co-runs simultaneously with zero swapping.
2. **Radiance `2.10.1` regression:** `2.10.1` hit a `moe_gemm_q_gated` trellis kernel resolution error on `qwen3.8-next-flash-uncensored-iqr-v4.rad` at startup; pin **`radiance:2.9.0`** until fixed upstream.
3. **Lossless `WIRE=exact` beat lossy `WIRE=wht6`:** `wht6` was slower at x1 (`191.9–202.6` vs `222.7`) and introduces all-reduce approximation error — rolled back.
4. **Adaptive draft window (`draft-window: adaptive`, `NSPEC=6`, `draft-coupling: on`, `draft-hybrid: on`)** beat `fixed` + `draft-suffix: on` + `traversal` on chat workloads.
5. **Do not run Radiance TP=4 (`GPUS=0,1,2,3`, `warm-up: true`) at 250 W/card** on a ~1,200 W PSU — simultaneous 4-GPU dense warmup can trip PSU OCP. Dual-x8 TP=2 draws ~500 W and already exceeds 280 tok/s.
