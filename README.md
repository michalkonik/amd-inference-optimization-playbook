# AMD Inference Optimization Playbook

A field notebook and actionable engineering playbook for squeezing maximum tokens/sec out of **AMD Radeon multi-GPU rigs** (ROCm 7.2+, RDNA 4 `gfx1201`, Vulkan RADV). Inspired by [@superalesha's RTX playbook](https://github.com/alesha-pro/inference-optimization-playbook), built from scratch for **Team Red**.

Every optimization here is **100% lossless** (unless explicitly labeled lossy) and measured end-to-end on a **4× AMD Radeon AI PRO R9700 (128 GB VRAM total)** workstation running open-weight frontier MoE and dense models. You can read it as a human reference **or clone the repo root directly as a skill for your coding agent** ([`SKILL.md`](SKILL.md)).

## Measured Wins (4× Radeon AI PRO R9700, 128 GB VRAM)

| Model & Setup | What Changed | Result (Vendor Sampling, Lossless) |
|---|---|---|
| [DeepSeek-V4.1-Flash-1214](cases/deepseek-v4.1-flash.md) (748B MoE, `IQ1_M` + DSpark, 4 GPUs) | `llama.cpp` Vulkan → `llama.cpp` ROCm → Project Maya `maya-ds4` TP=4 (`MAYA_DS4_TP_GGUF_UNEVEN=1`, `DS4_ROUTE_FUSE=2`, `DS4_LATE_POST=1`, `DS4_MARKOV_Q8=1`, `DS4_DRAFT_COST=1`, `DS4_PROMPT_FAST=1`, `DS4_INDEX_TC_GFX12=1`, `--reserve-mib 768`, `--prefill-chunk 2048`, `--max-context 262144`) + OS/OverDrive tuning | Chat x1: **23 → 37.5 → 97.5–101.1 tok/s** (+340%); Code 16K x1: **23 → 57.6 → 123.4 tok/s** (peak **130.6**); **256k ctx** in 58.1 MiB KV/GPU; 99.9–100% VRAM expert hit; PSU-safe at full 250 W/card |
| [Mistral 5 Nano 95B](cases/mistral-5-nano-95b.md) (`NemoChonk-Nano-95B-A7B-Heretic` MXFP4 + MTP, 4 GPUs) | Project Maya `maya-nemochonk` TP=4 (`host-AR-f16`, HIP Graph capture, `--kv q8`, `--drafting mtp+lookup`, `MAYA_NC_PREFILL_AR_I8=1`, `--parallel 1`) | Chat x1: **147.8–159.4 tok/s**; Code 16K x1: **155.1–165.3 tok/s** (peak **174.5**, `206` bursts); cold TTFT **9.91 s** (`1,100 pp/s`); **262k ctx** in 5.48 GiB KV; 18 s load |
| [Qwen3.8-Flash-Next](cases/qwen3.8-flash-next.md) (2 GPUs, `0,2` dual-x8) | Radiance `1.13.0` FP8 → `2.9.0` IQR-V4, moved from `0,1` (x8+x4) to **`0,2` (dual-x8)**, `KVDT=i8`, adaptive draft window (max 6) + hybrid draft + OS/OverDrive (`1350 MHz` MCLK / `-40 mV`) | Chat x1: **161.8 → 225.7 tok/s** (+39.5%); Code 16K x1: **198.3 → 282.5 tok/s** (+42.5%, cold TTFT **1.57 s / 7,336 pp/s**); Code 16K x2: **327.6 → 446.7 total tok/s** (+36.4%) |
| [Qwen4-35B-A3B](cases/qwen4-35b-a3b.md) (2 GPUs, `1,3` co-running with Qwen3.8) | Radiance `2.9.0` `IQ8R-V4` + DFlash2 + runtime uncensoring control vector, `KVDT=i8`, 262k ctx × 8 slots | Chat x1: **209.3–210.5 tok/s**; Code 16K x1: **249.1–281.2 tok/s** (cold TTFT **1.03 s / 11,196 pp/s**); Code 16K x4: **698.4 total tok/s**; 20 s cold start |
| [Gemma 4 26B-A4B](cases/dense-and-vulkan-models.md) (Vulkan RADV, 2-GPU pool) | Audited `vulkaninfo` PCIe bus IDs vs `amd-smi`: old `GGML_VK_VISIBLE_DEVICES=3,4` was putting half the pool on the **Ryzen iGPU (`VK4`)**; fixed to `0,3` (= HIP `1,3`) + upgraded `llama.cpp` to `77ea610` | Load **36 s → 9 s**; Decode **10 → 100 tok/s** (10× fix on pool); Single-GPU `77ea610`: **141.4 tok/s** code16k / **193.8 total** @ x2 |
| [Rig-Wide OS & OverDrive](playbook/01-os-kernel-and-overdrive.md) (4× R9700) | `iommu=pt pcie_aspm=off amdgpu.runpm=0`, CPU `performance` governor/EPP, `vm.swappiness=10`, `COMPUTE` DPM profile, bit-exact verified `OD_MCLK=1350 MHz` (+7.2% BW) + `VDDGFX=-40 mV` | Effective GDDR6 BW: **545.5 → 584.7 GB/s/card** (`bit_errs=0`); **+8–14%** on Qwen3.8 code16k and **+6–10%** on DeepSeek-V4.1 TP=4 across the board |

### Negative Results (What Did NOT Work — Save Yourself Hours)

- **PCIe P2P all-reduce on AM5 consumer root complex (`DS4_AR_P2P=2`, `MAYA_NC_AR_P2P=1`):** Even after patching `maya-ds4` to use uncached HIP VRAM (`hipDeviceMallocUncached`) so all 4× R9700s ran P2P without hanging, **host-mapped DDR5-5200 RAM beat P2P by +12–35%** on both `maya-ds4` and `maya-nemochonk` because AM5 PCIe P2P bounces through the CPU IOD anyway and adds BAR0 contention.
- **GDDR6 MCLK ≥ 1400 MHz on multi-card R9700:** Card 0 scaled linearly to `1450 MHz` (`628.7 GB/s`), but Card 1 hit silent GDDR6 ECC retries at `1400 MHz` (`577.9` vs `615.3 GB/s`) and locked up at `1425–1450 MHz`. **`1350 MHz` (+7.2% BW)** is the rock-solid 4-card ceiling.
- **`DS4_AR_HOST=4` during 4-GPU dense prefill:** Running 16 host CPU threads at 100% simultaneously with 4×250 W GPUs during `4096`-token dense prefill tripped the PSU OCP. Removing `DS4_AR_HOST=4` and setting `--prefill-chunk 2048` kept 4-GPU TP=4 100% PSU-safe at the full 250 W/card cap (`1,005 W` peak).
- **`--reserve-mib 384` on 95%+ VRAM-packed TP=4:** Triggered silent `amdgpu` VRAM→GTT eviction (`2.4 GB` spilled to PCIe x4 GTT on GPU 1), collapsing `code16k` from `130` to `34–51 tok/s`. Raising `--reserve-mib 768` + `DS4_RING_MB=128` eliminated GTT eviction completely.
- **`--parallel 2` on `maya-nemochonk`:** Disabled the single-stream MTP fast path (`174.5 → 119.8 tok/s` at x1) with zero concurrency scaling (`118.8` total at x2).
- **`WIRE=wht6` (lossy all-reduce) on Radiance 2.9.0:** Was both lossy AND slower at x1 than `WIRE=exact` on dual-x8 GPUs `0,2`.
- **`DS4_IQ_PERSIST=1` on 64-CU R9700:** Added wave-scheduling jitter (+10% latency spikes); only helps on ≤60 CU AMD GPUs.
- **`llama.cpp` `77ea610` `--split-mode tensor` on `deepseek41` `IQ1_M`:** Upstream CPU spin-hang during tensor sharding (both `mmap` and `dio`).

---

## Start Here

| You want to | Open |
|---|---|
| Diagnose your bottleneck by symptom or regime | [playbook/00-start-here.md](playbook/00-start-here.md) |
| Tune Linux kernel, CPU governor, and R9700 OverDrive safely | [playbook/01-os-kernel-and-overdrive.md](playbook/01-os-kernel-and-overdrive.md) |
| Map HIP ↔ Vulkan ↔ PCIe lanes and avoid the iGPU trap | [playbook/02-pcie-topology-and-device-mapping.md](playbook/02-pcie-topology-and-device-mapping.md) |
| Choose the right engine (Radiance vs Project Maya vs llama.cpp ROCm/Vulkan) | [playbook/03-engine-selection-rocm-vs-vulkan.md](playbook/03-engine-selection-rocm-vs-vulkan.md) |
| Fix silent GTT eviction and 4-GPU PSU trips without lowering power caps | [playbook/04-vram-gtt-eviction-and-psu-budgeting.md](playbook/04-vram-gtt-eviction-and-psu-budgeting.md) |
| Tune speculative decoding (DSpark, MTP, DFlash2, suffix lookup) | [playbook/05-speculative-decoding-on-amd.md](playbook/05-speculative-decoding-on-amd.md) |
| Search every tested hypothesis by tag (`#rdna4`, `#p2p`, `#psu`, etc.) | [ledger/hypotheses.md](ledger/hypotheses.md) |
| See full optimization paths per model | [cases/README.md](cases/README.md) |
| Follow reproducible experiment & bring-up checklists | [protocol/experiment-rules.md](protocol/experiment-rules.md) |
| Check low-level R9700 hardware, risers, BIOS bifurcation & Netdata | [hardware/](hardware/) · [findings/](findings/) · [monitoring/](monitoring/) |

---

## Repository Layout

```text
SKILL.md           Agent skill entry point (clone into ~/.agents/skills/ or ~/.claude/skills/)
playbook/          Actionable optimization chapters (OS/OverDrive, PCIe, engines, VRAM/PSU, spec-dec)
cases/             Rig spec + end-to-end model optimization paths (DeepSeek-V4.1, Mistral 5 Nano, Qwen3.8, Qwen4, Gemma/Bielik)
ledger/            Tag-searchable hypothesis ledger with verdicts, numbers, and "revisit when" criteria
protocol/          Situation card, experiment rules, and new-model bring-up checklist
hardware/          Physical 4x R9700 build notes: BIOS bifurcation, M.2 risers, PCIe lanes, ROCm install, thermals
findings/          16 deep-dive AMD ROCm / kernel / driver hardware findings
tuning/            Reference gpu-tuning.sh + systemd unit (250 W, COMPUTE profile, 1350 MHz MCLK, -40 mV UV, fan curve)
monitoring/        Netdata amdgpu plugin, gpu-status CLI, NVMe SMART helper
```

## Use It With a Coding Agent

The repo root is a standard agent skill directory:

```bash
git clone https://github.com/michalkonik/amd-inference-optimization-playbook ~/.agents/skills/amd-inference-optimization-playbook
```

Then ask your agent:
- *"My 4× R9700 rig drops to 35 tok/s on long context — check for GTT eviction and fix it."*
- *"Plan the bring-up of a 100B MoE on 4× AMD RDNA 4 GPUs with mixed x8/x4 PCIe lanes."*
- *"Check `ledger/hypotheses.md` before trying PCIe P2P all-reduce on an AM5 motherboard."*

## Related Repositories

- **Raw benchmark archive (JSONs + charts):** [local-llm-bench-results](https://github.com/michalkonik/local-llm-bench-results)
- **Engine-neutral streaming benchmark suite:** [local-llm-perf-bench](https://github.com/michalkonik/local-llm-perf-bench)
- **Live symlinked 4× R9700 inference configs:** [local-llm-rig-config](https://github.com/michalkonik/local-llm-rig-config)
- **Public local-LLM tools (MCP server, GPU widget, VRAM BW sweep):** [local-rig-tools](https://github.com/michalkonik/local-rig-tools)
- **Public agent skills:** [local-rig-skills](https://github.com/michalkonik/local-rig-skills)

MIT License — [@local_agents](https://x.com/local_agents)
