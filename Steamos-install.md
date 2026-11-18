# SteamOS — Post-Boot Setup

Boot into SteamOS via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

SteamOS is Valve's custom Arch-based distribution, tuned for gaming. The root partition label is `SteamOS` — the initrd derives `root=LABEL=SteamOS` automatically.

On first boot, SteamOS runs its initial configuration wizard. Follow the prompts to set up your account, network, and preferences.

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3, latest kernel recommended |
| WiFi / BT | Firmware included in image | Usually works out of the box |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |

## Gaming features

SteamOS provides a console-like gaming experience:

```bash
# Steam starts automatically in Big Picture Mode
# Use a controller to navigate
# Add non-Steam games via Steam → Library → Add a Game → Add a Non-Steam Game
```

### Performance modes

SteamOS includes built-in performance profiles accessible from the Quick Access menu:

- **Battery saver** (lower clock, quieter)
- **Balanced** (default)
- **Performance** (maximum clocks)

Switch between them depending on whether you're using AC power or want quieter operation.

### Proton and compatibility

SteamOS uses Proton Experimental by default for best compatibility. You can also pin specific Proton versions per-game:

```
Steam → Settings → Compatibility → Force the use of a specific Proton version
```

Check [ProtonDB](https://www.protondb.com) for community-reported compatibility scores.

## Developer access

SteamOS locks down many system services by default. To enable developer mode:

```
Quick Access Menu → Settings → System → Developer → Enable Developer Mode
```

This unlocks SSH access and gives you `sudo` privileges. Note: enabling developer mode may trigger Steam's offline-mode checks and affect cloud sync.

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /mnt/boot/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **Multi-part image**: SteamOS ships as 2 parts (`ps5-steamos-os.img.xz` + `.part2`). Download both before starting.
- **Updates**: SteamOS updates are managed by Valve's overlay. Avoid manual `pacman` updates — they can break the image.
- **Homebrew apps**: SteamOS is designed as a gaming appliance. Installing non-Gaming-mode apps requires developer mode and careful package management.
- **Sleep/wake**: Going to rest mode preserves the game state; wake normally via power button. The exploit must be re-run each time you cold-start.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.