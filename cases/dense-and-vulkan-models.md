# Case: Gemma 4 26B-A4B, Bielik 11B Dense & Vulkan RADV Tuning

- **Engine:** `llama.cpp` Vulkan (`77ea610`, built with Vulkan SDK `1.4.363.0`, `-DGGML_VULKAN=ON -DGGML_NATIVE=ON -DCMAKE_BUILD_TYPE=Release`) on Mesa RADV `25.2.8`
- **Tags:** `#rdna4` `#vulkan` `#igpu-trap` `#dense` `#llamacpp`

## 1. The 10× Vulkan iGPU Trap (`gemma-4-26b-a4b-pool`)

On multi-GPU AMD systems with a Ryzen iGPU, **Vulkan and HIP enumerate GPUs in different orders** (see [PCIe & Device Mapping](../playbook/02-pcie-topology-and-device-mapping.md)):
- Setting `GGML_VK_VISIBLE_DEVICES=3,4` accidentally placed half the 2-GPU pool on **`VK4` (Ryzen `gfx1036` iGPU)**!
- Result: 36 s model load and **10 tok/s** decode.
- Fix: Audited `vulkaninfo` PCIe bus IDs against `amd-smi list` and set `GGML_VK_VISIBLE_DEVICES=0,3` (= HIP `1,3`, both discrete R9700s).
- Result: Load dropped **36 s → 9 s**, decode jumped **10 → 100 tok/s (10× speedup)**.

## 2. `llama.cpp` Vulkan `0ce8cd1` → `77ea610`

### Gemma 4 26B-A4B (`Q8_0`, 1× R9700, MTP + `ngram-mod`, `temp=1.0 top_p=0.95 top_k=64`)

| Build | `chat x1` | `code16k x1` | `chat x2` (per / total) | `code16k x2` (per / total) |
|---|---:|---:|---:|---:|
| `0ce8cd1` | 137.3–141.3 | 127.5–135.4 | 86.6–88.9 / 173.2–177.8 | 73.7–89.4 / 147.5–178.8 |
| **`77ea610`** | 137.6–139.8 (-1.1%) | **135.5–141.4** (+4.4%) | **93.7–96.9 / 187.4–193.8** (+9.0%) | **82.7–90.6 / 165.4–181.3** (+1.3%) |

### Bielik 11B v3.0 (Dense `Q8_0`, 1× R9700, `temp=0.7 top_p=0.95 top_k=40`)

| Build | `chat x1` | `code16k x1` | `code16k` Cold TTFT |
|---|---:|---:|---:|
| `0ce8cd1` | 47.3–48.1 | 38.6–38.7 | 7.53 s |
| **`77ea610`** | 47.0–47.4 (-1.5%) | 37.6–37.7 (-2.6%) | **6.76 s** (**-10.2% / +11.4% prefill**) |

## When to Use Vulkan vs ROCm on `gfx1201`

- **Single-GPU / small MoE / dense (`≤ 35B`):** `llama.cpp` Vulkan RADV is fast, rock-solid, zero ROCm overhead, and co-runs cleanly alongside ROCm containers.
- **Large multi-GPU MoE (`95B–748B`, `IQ1_M` / `MXFP4`):** Native ROCm (`Project Maya` or `Radiance`) is **2.7× to 5× faster** than Vulkan.
