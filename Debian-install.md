# Debian — Post-Boot Setup

Boot into Debian via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

Debian uses Debian-init or systemd depending on the variant. The root partition label is `debian` — the initrd derives `root=LABEL=debian` automatically.

## Useful packages

```bash
sudo apt update && sudo apt upgrade -y        # update everything
sudo apt install neovim htop git curl wget    # essentials
sudo apt install firmware-linux-nonfree       # closed-source firmware (required for WiFi/BT)
sudo apt install firmware-misc-nonfree        # additional firmware blobs
```

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3, requires newer kernel |
| WiFi / BT | `brcmfmac` + firmware | Requires non-free firmware package |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |
| Audio | `snd-hda-intel` | HDMI/DisplayPort audio |

### WiFi / Bluetooth firmware

Debian's free-only repository does not include proprietary firmware. You need to enable the `non-free` component and install the firmware packages:

```bash
# Add non-free to /etc/apt/sources.list
echo "deb http://deb.debian.org/debian bullseye main contrib non-free" | sudo tee -a /etc/apt/sources.list
sudo apt update
sudo apt install firmware-linux-nonfree firmware-brcm80211
```

After installing, the WiFi and Bluetooth will work on the next boot.

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /media/usb0/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **apt security updates**: Ensure `security.debian.org` mirrors are configured for your Debian version.
- **ConsoleKit / systemd-logind**: If login prompts appear instead of a graphical session, check that `systemd-logind` is running: `sudo systemctl enable --now systemd-logind`.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.