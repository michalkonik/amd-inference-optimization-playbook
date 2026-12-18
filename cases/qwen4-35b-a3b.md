# Case: Qwen4-35B-A3B Uncensored (2× R9700 Co-Running on `gpu13`)

- **Model:** `StillDeadcode/qwen4-35b-a3b-iqr-v4` (`qwen4-35b-a3b-iq8r-v4-df2-1215.rad`, 54.5 GiB) + runtime uncensoring control vector `StillDeadcode/radiance-vectors/qwen4-35b-a3b-qwen4exp-2048-40-control-vector.gguf`
- **Engine:** `stilldeadcode/radiance:2.9.0` (ROCm `gfx1201`), `GPUS=1,3` (co-runs live alongside `qwen3.8-flash-next` on `GPUS=0,2`), `KVDT=i8`, `NGRAM=ram`, `NSPEC=3`, `262k` ctx × 8 slots, 20 s cold start.
- **Tags:** `#rdna4` `#rocm` `#radiance` `#tp2` `#dflash2` `#co-run` `#control-vector`

## Measured Performance (`qwen4-35b-iq8r-df2-gpu13.json`)

| Concurrency | `chat` (per / total tok/s) | `code16k` (per / total tok/s) | `code16k` Cold TTFT |
|---:|---:|---:|---:|
| **x1** | **209.3–210.5** | **249.1–281.2** | **1.03 s** (`11,196 pp/s`) |
| **x2** | **160.6–161.9 / 321.2–323.7** | **203.2–208.2 / 406.4–416.4** | — |
| **x4** | **126.6–132.3 / 506.3–529.3** | **167.8–174.6 / 671.4–698.4** | — |

## Key Findings

1. **Runtime control vector uncensoring:** Applying the `radiance-vectors` control vector at runtime preserves the exact `IQ8R-V4` + `DFlash2` speed (zero tok/s overhead) without needing a separate abliterated quant.
2. **Ideal multi-agent subagent workhorse:** Even on the slower PCIe x4 pair (`GPUS=1,3`), `Qwen4-35B-A3B` hits **698.4 total tok/s** across 4 concurrent agent streams while `Qwen3.8-Flash-Next` remains resident on `GPUS=0,2` with zero swapping.
3. **Smoke tests:** Answer, OpenAI tool calling, and vision all verified live via `llama-swap`.
