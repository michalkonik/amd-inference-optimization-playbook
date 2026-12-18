# 02 · PCIe Topology, Device Mapping & P2P on Consumer AM5

## 1. Never Trust Device Index Numbers Across APIs

On multi-GPU AMD systems, **HIP (`amd-smi`) and Vulkan (`vulkaninfo`) enumerate the exact same physical cards in different orders**. And if your CPU has an integrated GPU (Ryzen 7000/9000 `gfx1036`), it shows up as a 5th device!

Always build a PCIe-bus truth table before writing any config:
```bash
# HIP order + PCIe bus:
amd-smi list
# Vulkan order + PCIe bus:
vulkaninfo 2>/dev/null | grep -E 'deviceName|pciBus'
```

On our 4× R9700 rig, `GGML_VK_VISIBLE_DEVICES=3,4` accidentally put half a 2-GPU pool on the **Ryzen iGPU (`VK4`)**, dropping decode from **100 tok/s to 10 tok/s**. Fixing it to `0,3` (= HIP `1,3`) immediately restored 10× speed.

## 2. Pair Uniform PCIe Lanes for TP=2

Consumer AM5/desktop boards with M.2-to-PCIe risers typically yield mixed lane widths (e.g., two slots at **PCIe Gen5 x8** = `28.5 GB/s` and two at **PCIe Gen5 x4** = `14.4 GB/s`).

- Always put your **primary TP=2 model** on the **dual-x8 pair** (`GPUS=0,2`). Moving `Qwen3.8-Flash-Next` from `0,1` (x8+x4) to `0,2` (x8+x8) cut `code16k` cold TTFT by **-25.6%** (`2.15 s → 1.60 s`) and lifted `x2` throughput by **+17%**.
- Put co-running secondary models (`Qwen4-35B-A3B`, `Gemma 4` pool) on the **dual-x4 pair** (`GPUS=1,3`).
- Note: endpoint sysfs (`current_link_width`) often reports `x16` even on an x4 riser — always verify actual link width on the **upstream root port** (`lspci -vv` or `amd-smi`) or measure H2D bandwidth.

## 3. Why Host-Mapped DDR5 Beats PCIe P2P on AM5 Consumer Boards

It is intuitive to assume GPU-to-GPU PCIe P2P all-reduce beats bouncing through system RAM. **On consumer AM5 motherboards (no PCIe switch), the opposite is true:**

| Engine & Model | Host-Mapped DDR5-5200 | PCIe P2P (`hipDeviceMallocUncached`) | Winner |
|---|---:|---:|---|
| `maya-ds4` DeepSeek-V4.1 TP=4 (`code16k`) | **110.9–130.6 tok/s** (`777 pp/s`) | 80.8–91.8 tok/s (`549 pp/s`) | **Host-mapped (+28%)** |
| `maya-nemochonk` Mistral 5 Nano TP=4 (`code16k`) | **155.1–174.5 tok/s** (`1,108 pp/s`) | 141.5–164.1 tok/s (`848 pp/s`) | **Host-mapped (+12% dec / +30% pp)** |

**Why:** Without a dedicated PCIe switch (PLX/Broadcom), peer writes still traverse the CPU IOD, and uncached writes into GPU 0's BAR0 contend with GPU 0's own VRAM traffic. Dual-channel DDR5-5200 sits directly on the CPU IOD with a single hop from every GPU. Keep `MAYA_NC_AR_P2P=0` and leave `DS4_AR_P2P` unset on AM5.
