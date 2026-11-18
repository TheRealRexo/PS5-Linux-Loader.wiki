# CachyOS — Post-Boot Setup

Boot into CachyOS via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

CachyOS ships with the Bore scheduler and preemptible kernel pre-configured. The root partition label is `cachyos` — the initrd derives `root=LABEL=cachyos` automatically.

## Useful packages

```bash
sudo pacman -Syu                              # update everything (pacman handles mirrors)
sudo pacman -S neovim htop git curl           # essentials
sudo pacman -S btrfs-progs e2fsprogs          # filesystem tools
sudo pacman -S linux-cachyos-headers          # DKMS headers if needed
```

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported, Zen 3 scheduler tuned |
| GPU (Pro) | `amdgpu` | RDNA 3 |
| WiFi / BT | Firmware loaded from `linux-firmware` | See below |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |

### WiFi / Bluetooth firmware

```bash
sudo pacman -Syu linux-firmware   # may need fresh version for your chip
# If missing specific blobs, download from: https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/
```

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /mnt/boot/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## CachyOS-specific optimisations

CachyOS ships with a tuned kernel and scheduler. To get the most out of it:

```bash
# Enable the BORE scheduler (preconfigured in kernel but verify active)
cat /sys/kernel/debug/sched/features | grep -i bore

# Switch to the cachyos governor for CPU frequency scaling
sudo sysctl kernel.sched_cfs_scale=20

# Verify all 16 threads are visible
nproc
lscpu | grep -i "cpu(s)"
```

## Known issues

- **PipeWire vs PulseAudio**: CachyOS defaults to PipeWire. If audio has issues, check with `pactl info`.
- **Steam Proton**: For gaming, enable Steam Play in Steam settings. CachyOS packaging typically works well with Proton-GE.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.