# 03 · Engine Selection on AMD RDNA 4 (`gfx1201`)

Engine choice is the single largest performance multiplier on AMD GPUs — often **2× to 5×** larger than any flag or overclock.

## Decision Matrix

| Workload / Model Family | Best Engine on `gfx1201` | Why | Measured Peak (4× R9700) |
|---|---|---|---|
| **DeepSeek-V4.1-Flash (748B MoE, `IQ1_M` + DSpark)** | **Project Maya `maya-ds4`** (ROCm HIP) | Uneven TP=4 across 4 GPUs (`MAYA_DS4_TP_GGUF_UNEVEN=1`), 99.9% VRAM expert profile, fused RDNA4 kernels. `llama.cpp` ROCm is 2.7× slower (layer split); `llama.cpp` Vulkan is 5× slower. | **101 chat / 131 code16k tok/s** |
| **Mistral 5 Nano 95B (`NemoChonk` MXFP4 + MTP)** | **Project Maya `maya-nemochonk`** (ROCm HIP) | Native TP=4 + HIP Graph capture (`MAYA_NC_GRAPH=1`), Q8 KV (5.48 GiB @ 262k), native sidecar MTP + lookup. | **159 chat / 175 code16k tok/s** (`206` bursts) |
| **Qwen3.8-Flash-Next / Qwen4-35B-A3B (`.rad` IQR-V4 + DFlash2)** | **Radiance `2.9.0`** (ROCm HIP) | Trellis IQR-V4 quants + DFlash2 speculative decoding + `KVDT=i8` + runtime control vectors. *(Pin `2.9.0` — `2.10.1` has a trellis kernel resolution regression on `qwen3.8`.)* | **226 chat / 283 code16k tok/s** (`698` @ x4 on Qwen4) |
| **Gemma 4 26B-A4B / Bielik 11B / Small Dense & MoE (`≤35B`)** | **`llama.cpp` Vulkan (`77ea610+`)** on Mesa RADV | Zero ROCm runtime overhead, fast startup (~4–9 s), easy co-running on spare GPUs without ROCm container overhead. | **141 tok/s** (Gemma 4), **47 tok/s** (Bielik 11B) |

## Compilation Hygiene (`gfx1201`)

When compiling `llama.cpp` ROCm or Project Maya natively on R9700:
- Always pass explicit `-DGPU_TARGETS=gfx1201` / `-DAMDGPU_TARGETS=gfx1201` (never let auto-detect pull in the `gfx1036` iGPU or strip RDNA 4 WMMA/FP8 paths).
- Enable rocWMMA Flash Attention in `llama.cpp` ROCm (`-DGGML_HIP_ROCWMMA_FATTN=ON`).
- Keep `HIP_FORCE_DEV_KERNARG=1` in ROCm serving environments to reduce kernel argument staging latency.
