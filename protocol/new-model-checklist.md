# New Model Bring-Up Checklist (AMD Multi-GPU)

1. **Check disk space & quant choice:** Prefer native/minimal-loss MoE quants (`MXFP4_MOE`, `IQR-V4`, `IQ1_M` for 700B+) + matching speculative drafter (`MTP`, `DSpark`, `DFlash2`).
2. **Pick the right engine:** Consult [`playbook/03-engine-selection-rocm-vs-vulkan.md`](../playbook/03-engine-selection-rocm-vs-vulkan.md).
3. **Map GPU indices:** Verify `HIP_VISIBLE_DEVICES` or `GGML_VK_VISIBLE_DEVICES` against PCIe bus IDs — never include the iGPU (`GPU 4`).
4. **Verify VRAM headroom & zero GTT eviction:** Run a `code16k` prompt and check `amd-smi metric -m` (`USED_GTT < 100 MB`).
5. **Verify PSU safety on 4-GPU prefill:** Start with `--prefill-chunk 2048` (or `512`), avoid `DS4_AR_HOST=4`, and log peak 4-GPU wattage.
6. **Run engine-neutral benchmark:** Measure `chat` + `code16k` with vendor sampling via `local-llm-perf-bench/server-bench/bench_stream.py`.
7. **Run live `llama-swap` smoke tests:** Verify basic answer, OpenAI tool calling, and (if multimodal) vision.
8. **Record results:** Save JSON to `local-llm-bench-results` and add a case + hypothesis entries to this playbook.
