# Reference Rig: 4× AMD Radeon AI PRO R9700 (128 GB VRAM)

## Hardware

| Component | Spec |
|---|---|
| **GPUs** | 4× AMD Radeon AI PRO R9700 (32 GB GDDR6 each = **128 GB VRAM**, `gfx1201`, RDNA 4, 64 CUs, 32 GB Large BAR enabled on all 4) |
| **CPU** | AMD Ryzen 7 9700X (8C / 16T, Zen 5, AM5, integrated `gfx1036` iGPU — **never assign LLMs to GPU 4**) |
| **RAM** | 128 GB DDR5-5200 (123.5 GiB usable) |
| **Storage** | 2 TB NVMe SSD |
| **OS / Stack** | Linux kernel 7.0, ROCm 7.2.4, Mesa RADV 25.2.8, Vulkan SDK 1.4.363.0, `llama-swap` front-end proxy |

## PCIe Topology & Device Index Map (Critical!)

HIP (`amd-smi`) and Vulkan (`vulkaninfo`) enumerate these 4 cards in **different orders**! Always verify via PCIe bus ID before assigning devices:

| PCIe Bus | HIP Index (`HIP_VISIBLE_DEVICES`) | Vulkan Index (`GGML_VK_VISIBLE_DEVICES`) | DRM Card | Host Link Width | Measured H2D/D2H | Best Use |
|---|---:|---:|---|---|---|---|
| `0000:03:00.0` | **0** | **1** | `card1` | **PCIe Gen5 x8** | 28.5 GB/s | Primary TP=2 pair (`0,2`) |
| `0000:06:00.0` | **1** | **0** | `card2` | PCIe Gen5 x4 | 14.4 GB/s | Secondary TP=2 pair (`1,3`) |
| `0000:09:00.0` | **2** | **2** | `card3` | **PCIe Gen5 x8** | 28.5 GB/s | Primary TP=2 pair (`0,2`) |
| `0000:19:00.0` | **3** | **3** | `card4` | PCIe Gen5 x4 | 14.4 GB/s | Secondary TP=2 pair (`1,3`) |
| `0000:1a:00.0` | **4** (iGPU) | **4** (iGPU) | — | Integrated | — | **EXCLUDE ALWAYS** |

## Persistent OS & GPU Tuning

- **GRUB (`GRUB_CMDLINE_LINUX_DEFAULT`):** `amdgpu.ppfeaturemask=0xfff7ffff iommu=pt pcie_aspm=off amdgpu.runpm=0`
- **CPU / VM:** `powerprofilesctl set performance` (`scaling_governor=performance`, `EPP=performance`), `vm.swappiness=10`
- **GPU (`gpu-tuning.service`):** `250 W` power limit (stock default 300 W, max 330 W), `COMPUTE` DPM profile (`power_dpm_force_performance_level=manual`), `OD_MCLK=1350 MHz` (+7.2% effective GDDR6 bandwidth: `545.5 → 584.7 GB/s/card`, bit-exact verified across all 4 cards), `OD_VDDGFX_OFFSET=-40 mV`, custom hotspot fan curve (`55°C→15%` to `90°C→100%`).
