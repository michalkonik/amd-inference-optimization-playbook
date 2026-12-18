# 01 · OS, Kernel & R9700 OverDrive Tuning

Every tweak here is persistent across reboots, 100% lossless, and leaves your GPU power limit intact.

## 1. Linux Kernel Boot Parameters (`/etc/default/grub`)

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash amdgpu.ppfeaturemask=0xfff7ffff iommu=pt pcie_aspm=off amdgpu.runpm=0"
```

- `amdgpu.ppfeaturemask=0xfff7ffff`: Unlocks OverDrive (custom fan curves, MCLK, `VDDGFX_OFFSET`) in `amdgpu`.
- `iommu=pt`: Switches AMD-Vi IOMMU to passthrough/identity domain, removing DMA translation overhead on multi-GPU transfers.
- `pcie_aspm=off`: Disables PCIe Active State Power Management so links stay at full Gen5 speed without wakeup stalls between micro-kernels.
- `amdgpu.runpm=0`: Disables runtime power management D3 sleep on multi-GPU cards.

Verify after reboot:
```bash
cat /proc/cmdline
dmesg | grep -iE 'iommu: Default domain|PCIe ASPM'
```

## 2. CPU Governor, EPP & Swappiness

LLM serving launches thousands of tiny kernels per second and runs host-side token sampling, routing, and all-reduce coordination. Default `powersave` / `balance_performance` adds measurable dispatch jitter.

```bash
powerprofilesctl set performance
# Verify both report "performance":
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference

# Keep mmap model weights and Engram tables in RAM:
echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-llm-perf.conf
sudo sysctl -p /etc/sysctl.d/99-llm-perf.conf
```

## 3. AMD `COMPUTE` DPM Profile

The `COMPUTE` power profile (`index 5` on `gfx1201`) keeps GPU clocks high between short kernels (~+9% decode on MoE models with thousands of tiny kernels/token):

```bash
echo manual > /sys/class/drm/card1/device/power_dpm_force_performance_level
echo 5 > /sys/class/drm/card1/device/pp_power_profile_mode
```

## 4. Safe R9700 GDDR6 OverDrive (`MCLK`) & Undervolt (`VDDGFX_OFFSET`)

Decode on LLMs is **memory-bandwidth bound**. Stock Radeon AI PRO R9700 GDDR6 runs at `1259 MHz` (`545.5 GB/s` effective). OverDrive exposes `OD_MCLK` up to `1500 MHz` and `OD_VDDGFX_OFFSET` down to `-200 mV`.

**CRITICAL WARNING — Silent GDDR6 ECC Retries:**
GDDR6 has hardware ECC replay. Pushing MCLK past a card's clean timing window does **not** immediately crash — instead, effective bandwidth **drops** silently before eventually locking up the host.

Measured 1 GiB bit-exact HIP copy sweep across our 4× R9700s:
- `1259 MHz` (stock): `545.5 GB/s` (`bit_errs=0`)
- `1350 MHz` (**+7.2% BW**): **`584.7 GB/s`** (`bit_errs=0` on all 4 cards — **rock-solid 24/7 ceiling**)
- `1400 MHz`: GPU 0 `607.0 GB/s`, **GPU 1 dropped to `577.9 GB/s` (ECC retries!)**
- `1425–1450 MHz`: Host hang during multi-card sweep

Apply the safe, verified profile (`1350 MHz` MCLK + `-40 mV` undervolt for higher sustained SCLK inside the 250 W budget):
```bash
for c in card1 card2 card3 card4; do
  f="/sys/class/drm/$c/device/pp_od_clk_voltage"
  echo "m 1 1350" > "$f"
  echo "vo -40" > "$f"
  echo "c" > "$f"
done
```
Undo instantly: `echo "r" > $f && echo "c" > $f`. See [`tuning/gpu-tuning.sh`](../tuning/gpu-tuning.sh) for the boot systemd unit.
