# Fedora — Post-Boot Setup

Boot into Fedora via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

Fedora uses GNOME by default with the latest kernel. The root partition label is `fedora` — the initrd derives `root=LABEL=fedora` automatically. First boot will run the Fedora setup wizard (language, network, user).

## Useful packages

```bash
sudo dnf update -y                        # update everything
sudo dnf install neovim htop git curl     # essentials
sudo dnf install kernel-devel kernel-headers  # DKMS headers if needed
sudo dnf config-manager --set-enabled rpmfusion-free rpmfusion-nonfree  # third-party repos
sudo dnf install ffmpeg x264 x265         # media codecs
```

Enable RPM Fusion for proprietary drivers and codecs:

```bash
sudo dnf install https://mirrors.rpmfusion.org/free/el/rpmfusion-free-release-9.noarch.rpm \
                  https://mirrors.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-9.noarch.rpm
sudo dnf update
```

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3, latest kernel recommended |
| WiFi / BT | `brcmfmac` + firmware | Non-free firmware in RPM Fusion |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |
| Audio | `snd-hda-intel` | HDMI/DisplayPort audio |

### WiFi / Bluetooth firmware

```bash
sudo dnf install brcmfmac-firmware
# Firmware lives in /usr/lib/firmware/brcm/
# After installation, reload the module or reboot:
sudo modprobe -r brcmfmac && sudo modprobe brcmfmac
```

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /boot/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **Latest kernel**: Fedora ships cutting-edge kernels which may have better PS5 support. Keep `kernel-update` enabled.
- **GNOME extensions**: Some GNOME extensions may conflict with PS5 hardware limitations (e.g., animations). Disable if performance suffers.
- **Flatpak vs native**: Fedora recommends Flatpak for apps. Use `flatpak` for sandboxed apps when possible.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.