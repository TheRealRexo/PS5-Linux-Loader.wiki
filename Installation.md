# Installation — USB boot

This page walks you through sending the payload and booting Linux for the first time using a USB stick. After this you can optionally move to the internal storage (M.2 or internal SSD) for USB-less boot.

## 1. Configure the PS5

- `Settings` → `System` → `Power Saving` → `Features Available in Rest Mode` → **Supply Power to USB Ports = Always**
- `Settings` → `HDMI` → **Enable HDMI Device Link = off**
- Recommended: disable automatic updates and automatic error reporting.

## 2. Get the OS image

Download a pre-built `.img` from the [latest release](https://github.com/TheRealRexo/PS5-Linux-Loader/releases/latest) (or build one yourself with the M.2 tools), then transfer the raw `.img` to the PS5 (FTP / WebUI upload / USB stick). You only need the raw `.img` file.

**Image sizes:**

| Distro | Filename | Parts | Size |
|--------|----------|-------|------|
| Arch | `ps5-arch-os.img.xz` | 1 | ~1.2 GB xz / 70 MB boot |
| Bazzite | `ps5-bazzite-os.img.xz` | 2 | ~2 GB + 1.76 GB xz |
| Bazzite Deck | `ps5-bazzite-deck-os.img.xz` | 3 | 2 GB × 2 + 1.2 GB xz |
| CachyOS | `ps5-cachyos-os.img.xz` | 1 | ~2 GB xz |
| Debian | `ps5-debian-os.img.xz` | 1 | ~1.7 GB xz |
| Fedora | `ps5-fedora-os.img.xz` | 1 | ~1.2 GB xz |
| Proxmox | `ps5-proxmox-os.img.xz` | 1 | ~970 MB xz |
| SteamOS | `ps5-steamos-os.img.xz` | 2 | 2 GB + 615 MB xz |
| Ubuntu 26.04 | `ps5-ubuntu2604-os.img.xz` | 1 | ~2 GB xz |

**Multi-part images**: large images are shipped as ≤2 GB parts (`filename`, `filename.part2`, `filename.part3`). If an image is split, download all parts and reassemble the raw `.img` before transferring it.

## 3. Put the image on a USB stick

Format a USB stick as exFAT or FAT32 (minimum 16 GB recommended; up to whatever your image needs plus extra). Copy the `.img` (and its `.part*` files) to the root of the stick.

> ⚠️ **File size limit:** If any single part is exactly 2 GB, keep it as one file. Split images are reassembled by you into the raw `.img` before transferring; no renaming is needed if you follow the naming pattern.

Supported boot ports: front bottom **Type-C** and rear **Type-A**. The front top Type-A is USB 2.0 (slower).

## 4. Send the payload

Run your **13.00 / 13.20 / 13.40 / 13.42 / 13.60** kernel exploit to reach a payload loader, then:

```bash
socat -t 99999999 - TCP:$PS5IP:9021 < ps5-linux-loader.elf
```

If successful the console enters **rest mode**. Wait for the orange LED to stop blinking and stay static, then press power to boot Linux. On success the **LED turns white**.

If it boots back into the PS5 OS you pressed the button too early or rest-mode features are not enabled. If it freezes instead of entering rest mode, disable any incompatible HEN/kstuff.

## 5. First boot

The payload reads the `.img` from USB, loop-mounts it via the patched initrd, and hands off to the guest OS. The first boot may take longer while the system resizes partitions and runs initial setup.

## What's next?

After you've booted successfully, choose your preferred storage path:

- **USB-less boot** — upload boot files + the `.img` to `/mnt/ext1/` so no USB stick is needed at boot. See [[USB-less boot]].
- **Install to internal M.2** — use `m2_init` + `ps5-osinstall` to store the OS as a file on the internal NVMe SSD. See [[M.2 Install]].
- **Post-boot configuration** — see the distro-specific wiki pages for setup tips (network, drivers, etc.) after you're running.
- **WebUI + FTP** — learn how to use the built-in WebUI (port 8080) and anonymous FTP (port 21) to manage images without a physical USB stick. See [[WebUI-and-FTP]].