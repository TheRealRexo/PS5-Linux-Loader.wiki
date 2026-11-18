# Bazzite (Deck) — Post-Boot Setup

Boot into Bazzite Deck via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## What is Bazzite Deck?

Bazzite Deck is the Steam Deck-tuned variant of Bazzite. It ships with a Deck-oriented UI (Steam Big Picture Mode as the default shell) optimised for controller-first gameplay. This image is larger (~6 GB compressed, split into 3 parts) because it includes additional Deck-specific packages and themes.

The root partition label is `bazzite-deck` — the initrd derives `root=LABEL=bazzite-deck` automatically.

## First-boot notes

The first boot will run the Bazzite initial setup wizard. Follow the prompts for language, network, and user account. After setup, the system boots directly into the Deck UI.

## Controller setup

Bazzite Deck supports PlayStation DualSense controllers out of the box:

```bash
# Check controller is detected
ls /dev/input/js*
dmesg | grep -i dualsense

# Steam Input handles mapping by default
# For custom bindings, go to Steam → Settings → Controller
```

USB and Bluetooth controllers are both supported. Pair Bluetooth controllers through the Deck UI's Bluetooth settings.

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3, latest kernel recommended |
| WiFi / BT | `brcmfmac` + firmware | Included in image |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |

## Bazzite-specific tools

Bazzite Deck includes helper scripts for common tasks:

```bash
# View system info
bazzite-info

# Toggle performance modes (if available)
# bazzite-performance-toggle   # check availability

# Check which kernel modules are loaded
lsmod | grep -E "amdgpu|brcm|nvme"
```

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /boot/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **Larger image**: This image is ~4–6 GB compressed and splits into 3 parts. Ensure your USB stick has enough space for all parts during the download/install process.
- **Performance mode**: The PS5 Phat/Slim shares cooling between CPU and GPU. Sustained heavy loads may thermal-throttle. Monitor temperatures with `sensors`.
- **Desktop Mode**: If you need a traditional desktop, access it via the Quick Access menu → "Switch to Desktop". However, the primary experience is Deck-style.
- **Sleep/wake**: Going to rest mode preserves the game state; wake normally via power button. The exploit must be re-run each time you cold-start.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.