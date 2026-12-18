# RDNA 4 (`gfx1201`) Kernel-Launch Bottlenecks, GTT `--ubatch-size` Scaling & Serving Traps

Migrated from early rig optimization notes (Sep–Oct 2026).

- **Tags:** `#rdna4` `#rocm` `#vulkan` `#llama-cpp` `#radiance` `#gtt` `#ubatch` `#spec-decoding` `#llama-swap`

---

## 1. Why `Qwen3.8-Flash-Next` Stalls at 33–36 tok/s in `llama.cpp` (`rocprofv3`)

Profiling `llama.cpp` on `Qwen3.8-Flash-Next` with `rocprofv3` showed **~3,400 GPU kernel launches per generated token** (~23 ms/token), mostly tiny ops. Because every kernel launch pays a fixed µs dispatch cost regardless of size, decode speed stayed flat at `33–36 tok/s` across every hardware/flag combination tested (layer split vs tensor split, ROCm vs Vulkan, Q4 vs Q5, 3 vs 4 GPUs, RCCL, HIP graphs).

- **Root cause:** Implementation launch-overhead bound, not memory-bandwidth bound.
- **Fix:** Engines with fused RDNA 4 kernels (e.g., `radiance`, fusing all-reduce + gated-residual and MoE ops) run the same model **3–6× faster on half the GPUs** (`200–283 tok/s` on 2× R9700).

---

## 2. `llama.cpp` Compute Buffers Hide in GTT (Not Process RSS) and Scale with `--ubatch-size`

On Linux `amdgpu`, `llama-server` RSS stays around `~0.5 GB` while its compute buffer allocates in **system RAM via GTT** (`/sys/class/drm/card*/device/mem_info_gtt_used`). When co-running a `llama.cpp` model alongside a host-RAM-heavy engine like `radiance`, a large `--ubatch-size` can silently push the machine into swap.

Measured on a single R9700 (`gemma-4-26b-a4b` Vulkan, 28 Oct 2026):

| Setting | GTT Used on GPU |
|---|---:|
| `--ubatch-size 2048` + `mmproj` + MTP | **9.8 GB** |
| `--ubatch-size 2048` (no `mmproj`/MTP) | 5.2 GB |
| `--ubatch-size 512` (no `mmproj`/MTP) | 1.9 GB |
| **`--ubatch-size 512` + `mmproj` + MTP** | **3.2 GB** (−6.6 GB RAM saved) |

**Takeaway:** Always monitor `mem_info_gtt_used` (not just `ps` RSS) when co-running engines, and drop `--ubatch-size` to `512` if GTT pressure causes swapping.

---

## 3. Speculative Decoding Must Be Benchmarked at Vendor Sampling (Never `temp=0`)

Greedy decoding (`temp=0`) inflates speculative draft acceptance rates far above real chat/agent traffic. Early sweeps averaging `temp=0` and `temp=1.0` overstated `Qwen3.8` (`~70` vs real `~47 tok/s`) and `Gemma 4` (`~170` vs real `~140 tok/s`). Always pass vendor sampling (`temp`, `top_p`, `top_k`) to `bench_stream.py`.

---

## 4. `llama-swap` Default `concurrencyLimit` Is `10`

`llama-swap` defaults to `concurrencyLimit: 10` per model entry. Any high-concurrency swarm entry (e.g., `SEQS=16` on 4 GPUs) will return **HTTP 429** to requests 11+ unless `concurrencyLimit: 20` (or higher) is explicitly set in `config.yaml`.
