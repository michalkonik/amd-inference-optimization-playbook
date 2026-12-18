# 00 · Start Here: Diagnostic Map

Pick your symptom or regime to jump directly to the proven fix on AMD Radeon (`gfx1201` / RDNA 4 / ROCm / Vulkan) rigs.

## By Symptom

| Symptom | Most Likely Cause | Fix |
|---|---|---|
| Model runs at **10 tok/s** on Vulkan when it should be 100+ | `GGML_VK_VISIBLE_DEVICES` includes the Ryzen iGPU (`VK4`) due to HIP↔Vulkan index mismatch | [02 · PCIe & Device Mapping](02-pcie-topology-and-device-mapping.md) |
| Long-context (`16k+`) suddenly collapses from **120 → 35 tok/s** | Silent `amdgpu` **VRAM→GTT eviction** into system RAM over PCIe | [04 · VRAM/GTT & PSU Budgeting](04-vram-gtt-eviction-and-psu-budgeting.md) |
| Rig **hard powers off** during 4-GPU dense prefill (no kernel panic) | PSU OCP trip from 4×250 W GPUs + 16-thread CPU all-reduce spike | [04 · VRAM/GTT & PSU Budgeting](04-vram-gtt-eviction-and-psu-budgeting.md) |
| Multi-GPU TP=4 is **slower with P2P enabled** than without | AM5 consumer root complex bounces P2P through CPU IOD + BAR0 contention | [02 · PCIe & Device Mapping](02-pcie-topology-and-device-mapping.md) |
| GDDR6 OverDrive MCLK looks higher in `hwmon` but **tok/s drops** | Silent **GDDR6 ECC error retries** past one card's timing ceiling | [01 · OS, Kernel & OverDrive](01-os-kernel-and-overdrive.md) |
| `llama.cpp` ROCm only gives 35–55 tok/s on 4× R9700 for 100B+ MoE | Layer split runs 1 GPU at a time; `--split-mode tensor` hangs on `deepseek41` | [03 · Engine Selection](03-engine-selection-rocm-vs-vulkan.md) |
| `MemAvailable` stays 40 GB low after unloading a ROCm container | Linux `amdgpu` TTM page pool hasn't shrunk yet (normal; auto-reclaims on allocation) | [04 · VRAM/GTT & PSU Budgeting](04-vram-gtt-eviction-and-psu-budgeting.md) |
| Speculative decoding hurts throughput or causes latency jitter | `--parallel 2` disabling MTP fast path, `--suffix-draft` too short (`3`), or `DS4_IQ_PERSIST=1` on 64 CUs | [05 · Speculative Decoding](05-speculative-decoding-on-amd.md) |

## By Regime

1. **First-time rig bring-up (OS + drivers + clocks):** Start at [01 · OS, Kernel & OverDrive](01-os-kernel-and-overdrive.md) → [02 · PCIe & Device Mapping](02-pcie-topology-and-device-mapping.md).
2. **Choosing an engine for a new model:** Read [03 · Engine Selection](03-engine-selection-rocm-vs-vulkan.md) + [New Model Checklist](../protocol/new-model-checklist.md).
3. **Squeezing the last 20–40% out of a working MoE:** Read [04 · VRAM/GTT & PSU Budgeting](04-vram-gtt-eviction-and-psu-budgeting.md) → [05 · Speculative Decoding](05-speculative-decoding-on-amd.md) → [Hypothesis Ledger](../ledger/hypotheses.md).
