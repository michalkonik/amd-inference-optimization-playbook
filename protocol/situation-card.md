# Situation Card

Fill this out before tuning or asking an agent to optimize an AMD GPU setup:

```yaml
hardware:
  gpus: "4x AMD Radeon AI PRO R9700 (32 GB, gfx1201, 64 CUs)"
  pcie_lanes: "GPU0 x8, GPU1 x4, GPU2 x8, GPU3 x4 (AM5 consumer root complex, no PCIe switch)"
  cpu_ram: "Ryzen 7 9700X (8C/16T), 128 GB DDR5-5200"
  psu_headroom: "250 W/card cap (1,000 W GPU max)"
model:
  name: ""
  total_active_params: ""
  quant_format: ""          # e.g., IQ1_M, MXFP4_MOE, IQR-V4, Q8_0
  drafter: ""               # e.g., DSpark, MTP, DFlash2, ngram-mod, none
workload:
  regime: ""                # fit-in-vram | hot-vram-cold-ram | heavy-offload
  concurrency: 1
  context_target: "32k"
tags: "#rdna4 #rocm #tp4 #am5"
```
