# Model Cases & Rig Reference

All measurements use [`local-llm-perf-bench/server-bench/bench_stream.py`](https://github.com/michalkonik/local-llm-perf-bench) with vendor sampling through `llama-swap` (`chat`: ~700 tok prose; `code16k`: ~11k–14k tok Python `argparse.py` + rewrite). Raw JSON archives live in [`local-llm-bench-results`](https://github.com/michalkonik/local-llm-bench-results).

## Rig

- [4× AMD Radeon AI PRO R9700 (128 GB VRAM) Workstation](rig.md)

## Model Cases

| Case | Architecture | Active / Total | Engine | GPUs | Context | `chat x1` | `code16k x1` | Cold TTFT (`code16k`) |
|---|---|---:|---|---:|---:|---:|---:|---:|
| [DeepSeek-V4.1-Flash-1214](deepseek-v4.1-flash.md) | Sparse MoE + Engram + DSpark (`IQ1_M`) | ~32B / 748B | Project Maya `maya-ds4` | 4 (TP=4) | 32k | **93.9–101.1** | **110.9–123.3** (pk 130.6) | 14.77 s (`777 pp/s`) |
| [Mistral 5 Nano 95B](mistral-5-nano-95b.md) | Latent MoE + MTP (`MXFP4_MOE`, Heretic) | 6.7B / 95.2B | Project Maya `maya-nemochonk` | 4 (TP=4) | 262k | **147.8–159.4** | **155.1–165.3** (pk 174.5) | 9.91 s (`1,100 pp/s`) |
| [Qwen3.8-Flash-Next](qwen3.8-flash-next.md) | Hybrid MoE + DFlash (`IQR-V4`) | MoE | Radiance `2.9.0` | 2 (`0,2` x8) | 200k | **208.2–225.7** | **229.9–282.5** | **1.57 s** (`7,336 pp/s`) |
| [Qwen4-35B-A3B](qwen4-35b-a3b.md) | MoE + DFlash2 (`IQ8R-V4` + cvec) | 3B / 35B | Radiance `2.9.0` | 2 (`1,3` x4) | 262k | **209.3–210.5** | **249.1–281.2** | **1.03 s** (`11,196 pp/s`) |
| [Gemma 4 26B-A4B & Dense](dense-and-vulkan-models.md) | MoE (`Q8_0`) / Dense 11B (`Q8_0`) | 4B / 26B | `llama.cpp` Vulkan `77ea610` | 1–2 | 64k–131k | **137.6–139.8** | **135.5–141.4** | 6.76 s (Bielik) |
