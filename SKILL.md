---
name: amd-inference-optimization-playbook
description: Field-tested AMD Radeon (ROCm / RDNA 4 / gfx1201 / Vulkan) multi-GPU LLM inference optimization playbook, hypothesis ledger, and diagnostic protocol. Use when tuning, debugging, or bringing up local LLMs on AMD GPUs.
---

# AMD Inference Optimization Playbook — Agent Entry Point

When helping an operator optimize, debug, or bring up local LLMs on AMD Radeon GPUs (especially RDNA 3/4, `gfx1100`/`gfx1201`, multi-GPU consumer/workstation rigs):

## Workflow

1. **Fill the situation card** ([`protocol/situation-card.md`](protocol/situation-card.md)) to establish GPU count, VRAM, PCIe lane widths, CPU/RAM, PSU headroom, engine, and workload regime.
2. **Check the hypothesis ledger first** ([`ledger/hypotheses.md`](ledger/hypotheses.md)) using tags (`#rdna4`, `#rocm`, `#vulkan`, `#tp`, `#p2p`, `#overdrive`, `#psu`, `#speculative`, `#vram-gtt`, `#pcie`, `#am5`) so you never re-test known dead ends (e.g., PCIe P2P on AM5 root complex, `MCLK >= 1400 MHz` on multi-card R9700, `DS4_AR_HOST=4` on 250 W 4-GPU prefill, or `llama.cpp` `--split-mode tensor` on `deepseek41`).
3. **Follow the symptom map** ([`playbook/00-start-here.md`](playbook/00-start-here.md)) to the exact mechanism chapter (`playbook/01`–`05`) or hardware finding (`findings/`).
4. **Match a reference case** ([`cases/`](cases/README.md)) for exact working launch flags and environment variables:
   - `cases/deepseek-v4.1-flash.md` (748B MoE, Project Maya `maya-ds4` TP=4)
   - `cases/mistral-5-nano-95b.md` (95B MoE, Project Maya `maya-nemochonk` TP=4)
   - `cases/qwen3.8-flash-next.md` (Radiance `2.9.0` IQR-V4, dual-x8 TP=2)
   - `cases/qwen4-35b-a3b.md` (Radiance `2.9.0` IQ8R-V4 + DFlash2 + control vector)
   - `cases/dense-and-vulkan-models.md` (`llama.cpp` Vulkan RADV & ROCm)
5. **Enforce experiment discipline** ([`protocol/experiment-rules.md`](protocol/experiment-rules.md)):
   - Change **one variable at a time**; always measure with **vendor sampling** (`temp > 0`), never greedy-only.
   - Check `amd-smi metric -m` for silent **GTT eviction** (`USED_GTT > 200 MB`) after every long-context test.
   - Never silently enable lossy shortcuts (`WIRE=wht6`, `--experts 5`, etc.) without flagging quality impact.
   - Verify any OverDrive MCLK change with a bit-exact VRAM pattern test across **every** card.
