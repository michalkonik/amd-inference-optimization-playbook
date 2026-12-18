# Case: Mistral 5 Nano 95B (`NemoChonk-Nano-95B-A7B`, 4× R9700)

- **Model:** `synthetic0x/NemoChonk-Nano-95B-A7B-Heretic-GGUF` (`MXFP4_MOE`, 51.39 GiB native MXFP4 routed experts + Q8_0 dense, Heretic minimal-KL uncensoring) + `ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF` (`mtp` MXFP4 drafter, 3.29 GiB)
- **Architecture:** 95.2B total / **6.7B active** latent MoE (512 experts top-10, 32 GDP + 8 sparse-MQA blocks, 1M trained context)
- **Tags:** `#rdna4` `#rocm` `#tp4` `#tp2` `#moe` `#mxfp4` `#speculative` `#mtp` `#hip-graph` `#am5`

## Optimization Progression

| Step | Config (`maya-nemochonk` `gfx1201`) | Load | `chat x1` | `code16k x1` | `code16k` Cold TTFT | Key Takeaway |
|---|---|---:|---:|---:|---:|---|
| 1 | 2-GPU dual-x8 TP=2 (`--gpus 0,2`, `131k` ctx, `1.41 GiB` KV, `host-AR-f16`, MTP+lookup) | **7.4 s** | 121.5–130.3 | 127.7–129.3 | 12.07 s (`904 pp/s`) | Ultra-fast load, fits in 64 GB VRAM (can co-run alongside a second model) |
| 2 | 4-GPU TP=4 + **`P2P-f16`** (`MAYA_NC_AR_P2P=1`, `MAYA_NC_AR_PUSH=1`, `--spec-min-p 0.2`, `262k` ctx) | 18.3 s | 130.6–142.3 | 141.5–164.1 | 12.91 s (`845 pp/s`) | AM5 P2P slower than host-mapped DDR5; `--spec-min-p 0.2` wasted draft time |
| 3 | 4-GPU TP=4 + `--parallel 2` + `MAYA_NC_PREFILL_AR_I8=1` | 18.5 s | 131.8–132.4 | 119.4–119.8 (`118.8` @ x2) | **9.18 s (`1,188 pp/s`)** | `PREFILL_AR_I8=1` boosted prefill +7.7%, **but** `--parallel 2` disabled single-stream MTP fast path |
| 4 | **Final Production TP=4** (`--gpus 0,2,1,3`, `host-AR-f16`, `MAYA_NC_GRAPH=1`, `MAYA_NC_MTP_GRAPH=1`, `MAYA_NC_PREFILL_AR_I8=1`, `--kv q8`, `262k` ctx, `--parallel 1`, `--drafting mtp+lookup`) | **18–19.5 s** | **147.8–159.4** | **155.1–165.3** (pk **174.5**, `206` bursts) | **9.91 s (`1,100 pp/s`)** | **+23–35% over TP=2**, 262k context in only **5.48 GiB KV**, PSU-safe at 250 W/card |

## Key Findings

1. **4-GPU TP=4 scales cleanly on 6.7B-active MoE:** Splitting 54.7 GiB across 4× R9700 (~13.7 GiB/card) doubles aggregate VRAM bandwidth (`~2,340 GB/s`) and boosts `code16k` decode by +35% over dual-x8 TP=2 (`129 → 165–175 tok/s`).
2. **Host-mapped DDR5-5200 (`MAYA_NC_AR_P2P=0`) beats `P2P-f16` on AM5** by +12% decode and +30% prefill — confirming the exact same PCIe root-complex physics seen on `maya-ds4`.
3. **Q8 KV cache is absurdly compact:** Sparse-MQA + `--kv q8` uses only **5.48 GiB** for a full **262,144-token** context across 4 GPUs.
4. **Sidecar MTP works losslessly with Heretic weights:** Pairing the official `ggml-org` MXFP4 MTP drafter with the `synthetic0x` Heretic trunk achieves **72–75% MTP acceptance** while preserving 100% of the Heretic target distribution (every token is target-verified).

## Final Production Config

```json
{
  "exe": "/home/mkoniu/project-maya/build-gfx1201/maya-nemochonk",
  "args": [
    "--serve",
    "--model", "<model>/NemoChonk-Nano-95B-A7B-Heretic-MXFP4_MOE-00001-of-00002.gguf",
    "--mtp", "<model>/mtp-NemoChonk-Nano-95B-A7B-Preview-MXFP4.gguf",
    "--backend", "hip", "--gpus", "0,2,1,3",
    "--max-context", "262144", "--kv", "q8",
    "--prefill-chunk", "2048", "--drafting", "mtp+lookup"
  ],
  "env": {
    "HIP_VISIBLE_DEVICES": "0,1,2,3",
    "HIP_FORCE_DEV_KERNARG": "1",
    "MAYA_NC_TP": "1",
    "MAYA_NC_GRAPH": "1",
    "MAYA_NC_MTP_GRAPH": "1",
    "MAYA_NC_AR_F16": "1",
    "MAYA_NC_AR_P2P": "0",
    "MAYA_NC_PREFILL_AR_I8": "1"
  }
}
```
