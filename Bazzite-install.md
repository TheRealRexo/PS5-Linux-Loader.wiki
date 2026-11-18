# Bazzite — Post-Boot Setup

Boot into Bazzite via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

Bazzite is a gaming-focused derivative of Fedora that ships with Gamescope Session, Steam, and kernel tweaks pre-configured. The root partition label is `bazzite` — the initrd derives `root=LABEL=bazzite` automatically.

The first boot will run the Bazzite initial setup wizard. Follow the prompts for language, network, and user account.

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3, latest kernel recommended |
| WiFi / BT | Firmware included in image | Usually works out of the box |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |

## Steam and Gaming

Bazzite launches directly into Steam Big Picture Mode on boot. To get the most out of it:

```bash
# Check GPU is recognised
glxinfo | grep "OpenGL renderer"

# Verify ProtonGE is available (pre-installed on Bazzite)
ls ~/.steam/root/compatibilitytools.d/

# Test with a known-good game in Desktop Mode
# Switch from Big Picture to Desktop Mode via the Steam menu
```

### Game compatibility

Bazzite uses the [Steam Compatibility Tool](https://store.steampowered.com/analysis/) rankings. Games marked "Verified" or "Playable" should work well. Use the ProtonDB wiki for community reports.

### Proton versions

Bazzite ships Proton-GE by default for wider controller/support coverage. You can switch versions in Steam → Settings → Compatibility → force specific Proton version per-game.

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /boot/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Known issues

- **Gamescope Session**: Bazzite replaces GNOME with Gamescope Session. This is intentional — don't reinstall GNOME unless you want a desktop session alongside games.
- **First launch time**: The initial Steam library scan can take several minutes on large libraries. Be patient.
- **Sleep/wake**: Going to rest mode preserves the game state; wake normally via power button. The exploit must be re-run each time you cold-start.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.