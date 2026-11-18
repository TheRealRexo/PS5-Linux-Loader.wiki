# Arch Linux — Post-Boot Setup

Boot into Arch via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

Arch uses systemd. If the system hangs at boot, add `quiet splash` to the kernel cmdline in the WebUI. The root partition label is `ARCH` — the initrd derives `root=LABEL=ARCH` automatically.

## Useful packages

```bash
sudo pacman -Syu                          # update everything
sudo pacman -S neovim htop git curl       # essentials
sudo pacman -S xf86-video-amdgpu          # GPU drivers (Phat/Slim/Pro)
sudo pacman -S linux-firmware             # firmware blobs (WiFi/BT, audio)
```

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3, requires newer kernel |
| WiFi / BT | Firmware loaded from `linux-firmware` | See below |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |

### WiFi / Bluetooth firmware

The PS5's WiFi chip needs proprietary firmware blobs. Install them after boot:

```bash
sudo pacman -S brcmfmac-firmware   # for compatible chips
# Or copy blobs manually:
sudo cp /usr/lib/firmware/brcm/* /lib/firmware/
```

If your distro doesn't ship the right firmware, see the [Linux on PS5 wiki](https://github.com/PS5Linux/linux-on-ps5) for firmware download instructions.

## VRAM tuning

Some images reserve less VRAM than the console has available. To change it:

```bash
# Edit vram.txt on the USB boot partition (or create one)
echo "1536" | sudo tee /mnt/usb*/vram.txt   # MiB to reserve for the GPU
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **Steam Deck mode**: Bazzite Deck images have a built-in Steam Deck UI. Standard Arch does not — install Gamescope + Steam if desired.
- **Sleep/wake**: After going to rest mode, wake normally via the power button. The exploit is re-run each time.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active. Some firmwares throttle AP cores incorrectly.