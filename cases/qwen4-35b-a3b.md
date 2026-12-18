# Case: Qwen4-35B-A3B Uncensored (2× R9700 Co-Run & 4× R9700 Swarm)

- **Model:** `StillDeadcode/qwen4-35b-a3b-iqr-v4` (`qwen4-35b-a3b-iq8r-v4-df2-1215.rad`, 54.5 GiB) + runtime uncensoring control vector `StillDeadcode/radiance-vectors/qwen4-35b-a3b-qwen4exp-2048-40-control-vector.gguf`
- **Engine:** `stilldeadcode/radiance:2.9.0` (ROCm `gfx1201`), `KVDT=i8`, `NGRAM=ram`, `VISION=ram`, `NSPEC=3`, `262k` ctx.
- **Replaces:** `Qwen3.6-35B-A3B` (2 GPU & 4 GPU `x4`) and `Gemma 4 26B-A4B` (1 GPU & 2 GPU pool) — smarter, 2× context (`262k` vs `131k`), native vision, and **1.7×–2× faster**.
- **Tags:** `#rdna4` `#rocm` `#radiance` `#tp2` `#tp4` `#dflash2` `#co-run` `#control-vector`

## Measured Performance (OS-Tuned + 1350 MHz MCLK / -40 mV UV, Vendor Sampling `0.6 / 0.95 / 20`)

### 2-GPU Co-Run (`GPUS=1,3`, `TP=2`, `SEQS=8`, alongside Qwen3.8 on `GPUS=0,2`)
| Concurrency | `chat` (per / total tok/s) | `code16k` (per / total tok/s) | `code16k` Cold TTFT |
|---:|---:|---:|---:|
| **x1** | **238.2–248.8** | **327.0–335.4** | **0.98 s** (`11,712 pp/s`) |
| **x4** | **140.2–145.3 / 560.8–581.1** | **180.7–185.8 / 722.7–743.4** | **0.70 s** |

### 4-GPU Swarm (`qwen4-35b-a3b-x4`, `GPUS=0,2,1,3`, `TP=4`, `SEQS=16`, 25 s cold start)
| Concurrency | `chat` (per / total tok/s) | `code16k` (per / total tok/s) | `code16k` Cold TTFT |
|---:|---:|---:|---:|
| **x1** | **282.9–310.4** | **369.4–389.1** | **1.15 s** (`10,024 pp/s`) |
| **x4** | **180.3–184.5 / 721.3–738.2** | **234.1–357.8 / 936.3–1,431.0** | **0.62 s** |
| **x8** | **130.3–133.9 / 1,042.0–1,071.4** | **374.5–393.3 / 2,996.2–3,146.1** | **0.62 s** |

## DFlash2 Speculative Decoding A/B (2026-12-19, 2-GPU `1,3`)

| Variant | `chat` x1 | `code16k` x1 | `chat` x4 total | `code16k` x4 total | Verdict |
|---|---:|---:|---:|---:|---|
| **`NSPEC=3` + Radiance defaults** | **248.8** | **335.4** | **581.1** | **743.4** | **Winner — keep** |
| `NSPEC=6` | — | — | — | — | Rejected by Radiance (`DFlash2` requires `NSPEC+1` = power of 2) |
| `NSPEC=7` (block 8) + `adaptive`/`hybrid`/`MBT=8192` | 236.9 (`-4.8%`) | 313.3 (`-6.6%`) | 584.8 (`+0.6%`) | 519.9 (`-30.0%`) | Reverted — wider verify hurts concurrency |
| `NSPEC=3` + `adaptive`/`hybrid`/`MBT=8192` | 231.4 (`-7.0%`) | 312.1 (`-6.9%`) | 600.6 (`+3.3%`) | 456.7 (`-38.5%`) | Reverted — `draft-hybrid`/`MBT=8192` hurts DFlash2 |

## Key Findings

1. **DFlash2 power-of-two constraint:** `DFlash2`'s convolution masks block positions with `block_size - 1`, so `NSPEC + 1` must be a power of two (`NSPEC=3` → 4, `NSPEC=7` → 8). On R9700, `NSPEC=3` with default Radiance scheduler flags beats both `NSPEC=7` and `draft-hybrid`/`adaptive`.
2. **Runtime control vector uncensoring:** Applying `radiance-vectors` at runtime preserves full `IQ8R-V4` + `DFlash2` speed (zero tok/s overhead) without needing a separate abliterated quant.
3. **2× upgrade over `Qwen3.6-35B-A3B`:** At `TP=4` (`x4`), `Qwen4-35B` doubles single-stream speed (`283–310` vs `148–160 tok/s`) and exceeds **3,146 total tok/s** across 8 concurrent long-context coding streams.
