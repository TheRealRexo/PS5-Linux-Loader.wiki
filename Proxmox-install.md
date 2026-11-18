# Proxmox VE — Post-Boot Setup

Boot into Proxmox via [[Installation]] first, then follow these distro-specific tips.

## Boot options (WebUI)

When you send the payload from the WebUI, configure:

- **Install target** — `usb` for USB boot (default), or `m2` if you've already installed to M.2 via [[M.2 Install]]
- **Install size** — set to `0` to use the image's natural size; otherwise specify GiB
- **VRAM** — set to `0` for auto-detection from the image; override if needed

See [[WebUI-and-FTP]] for details.

## First-boot notes

Proxmox VE is a Debian-based virtualisation platform. The root partition label is `pve` — the initrd derives `root=LABEL=pve` automatically. On first boot you'll see the Proxmox login prompt at the console.

To access the web GUI after boot, find the PS5's IP address (`ip addr` or check the WebUI status page) and open `https://<PS5-IP>:8006` in a browser. Accept the self-signed certificate warning.

Default credentials: **root** / password set during initial setup.

## Hardware

| Component | Driver | Notes |
|-----------|--------|-------|
| GPU (Phat/Slim) | `amdgpu` | RDNA 2, VRS supported |
| GPU (Pro) | `amdgpu` | RDNA 3 |
| WiFi / BT | Firmware loaded from `linux-firmware` | May not be needed for server workloads |
| NVMe (M.2) | `nvme` | Kernel driver; shifted-GPT handled by `ps5-osinstall` |
| Ethernet | `sge` (custom) | Works out of the box |
| USB | xhci/hcd | Full support |

### WiFi / Bluetooth firmware

```bash
apt update && apt install firmware-linux-nonfree firmware-misc-nonfree -y
# Reload modules if needed
modprobe -r brcmfmac && modprobe brcmfmac
```

## VRAM tuning

To change VRAM reservation:

```bash
# On the USB stick's boot partition (vfat/exFAT):
echo "1536" | sudo tee /boot/vram.txt
```

Or set it in the WebUI before sending the payload — pass `0` for auto-detect.

## Useful commands

```bash
# Check cluster/node status
pveversion -v

# View available resources
lscpu | grep -E "CPU\(s\)|Thread|Core|Socket"
nproc

# Check storage devices
lsblk
pveceph status   # if Ceph is deployed

# Network configuration
ip addr
cat /etc/network/interfaces
```

## Known issues

- **Headless operation**: Proxmox runs best headless. Use the web GUI or SSH rather than a local console.
- **GPU passthrough**: Requires IOMMU enabled in BIOS and careful VM configuration. See [Proxmox GPU passthrough guide](https://pve.proxmox.com/wiki/Pci Passthrough).
- **Memory overhead**: Proxmox itself uses ~500 MB–1 GB RAM. Factor this in when choosing VM sizes.
- **Performance**: Run `stress-ng --cpu $(nproc)` to verify all 16 threads are active.