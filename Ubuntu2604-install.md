# Ubuntu 26.04 — Post-Boot Setup

Boot into Ubuntu via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

Ubuntu uses GNOME by default and systemd. The root partition label is `ubuntu` — the initrd derives `root=LABEL=ubuntu` automatically. First boot may trigger ubuntu-initial-setup (network connection, user creation). This runs inside the `.img` so changes persist across boots.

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

Ubuntu 26.04 ships with the non-free firmware in its repositories by default (restricted component enabled). If not, add it:

```bash
# Check that 'restricted' is enabled in Software & Updates → Ubuntu Software
# Or manually:
sudo sed -i 's/^Types: deb$/Types: deb\n  Types: deb\n  URIs: http:\/\/archive.ubuntu.com\/ubuntu\/\n  Suites: noble noble-updates noble-backports\n  Components: main restricted universe multiverse/' /etc/apt/sources.list.d/ubuntu.sources 2>/dev/null || true
sudo apt install firmware-linux-nonfree firmware-brcm80211
```

After installing, the WiFi and Bluetooth will work on the next boot.

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /media/ubuntu/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **First login**: The GNOME initial-setup wizard may take several minutes. Be patient.
- **Wayland vs X11**: Ubuntu defaults to Wayland. If you hit graphics glitches, switch to X11 at the login screen (gear icon → "Ubuntu on Xorg").
- **snapd slow startup**: Disabling snapd can speed up boot: `sudo systemctl disable --now snapd.service`. You can still install Flatpak as an alternative.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.