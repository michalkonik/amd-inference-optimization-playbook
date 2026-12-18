# 04 · Silent GTT Eviction, TTM Quirks & 4-GPU PSU Budgeting

## 1. Catching Silent `amdgpu` VRAM → GTT Eviction

Unlike CUDA (which throws a clear OOM error), Linux `amdgpu` **silently evicts excess VRAM allocations over PCIe into system RAM (GTT)**. Your model keeps running — just 3× to 4× slower!

**Always inspect `USED_GTT` after a long-context (`16k+`) run:**
```bash
amd-smi metric -m | grep -E 'GPU:|USED_VRAM|USED_GTT'
```
- **Healthy:** `USED_GTT < 100 MB` on every discrete GPU.
- **Evicting:** `USED_GTT > 500 MB` (we saw `2,397 MB` evicted on GPU 1 at `--reserve-mib 384`, collapsing `DeepSeek-V4.1` `code16k` from `130` to `34–51 tok/s`!).

**Fix:**
- Leave **≥ 640–768 MiB** VRAM reserve (`--reserve-mib 768` on `maya-ds4`).
- Shrink oversized prompt staging rings (`DS4_RING_MB=128` vs 400 MB default frees ~1.1 GB across 4 GPUs).
- Use `Q8` / `i8` KV cache (`--kv q8`, `KVDT=i8`) to cut KV footprint in half.

## 2. Linux `amdgpu` TTM Page Pool Quirk

After unloading a large ROCm container (e.g., 66 GiB Radiance), `/proc/meminfo` `MemAvailable` can appear ~40–50 GiB lower than expected. Those pages are sitting in the `amdgpu` TTM pool and are reclaimed automatically when the next process allocates memory — not a memory leak.

## 3. Preventing 4-GPU PSU OCP Trips Without Lowering GPU Power Caps

On a 4× 250 W GPU rig (~1,000 W GPUs + ~150 W CPU/board), **decode never trips the PSU** (~110–225 W/card, memory-bandwidth bound). Instant hard power-offs (PSU Over-Current / Over-Power Protection, with zero kernel panic or ACPI log) happen **only during simultaneous 4-GPU large-chunk dense prefill + heavy CPU load**.

Two ways to keep 4-GPU TP=4 **100% PSU-safe at your full 250 W/card cap**:
1. **Do NOT combine 100% 16-thread CPU all-reduce (`DS4_AR_HOST=4`) with 4×250 W GPU prefill.** Removing `DS4_AR_HOST=4` dropped total system peak well inside PSU limits while keeping full decode speed.
2. **Cap prefill chunk size (`--prefill-chunk 2048` or `512`).** Smaller chunks smooth transient power spikes during long prompts (`1,005 W` max across 4 cards on `DeepSeek-V4.1` `code16k`) with zero impact on decode tok/s.
3. **Avoid 4-GPU simultaneous `warm-up: true` in Radiance** (`GPUS=0,1,2,3`); use dual-x8 TP=2 (`GPUS=0,2`) for Radiance models instead.
