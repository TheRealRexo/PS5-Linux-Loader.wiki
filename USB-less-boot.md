# USB-less boot

The payload downloads the OS image directly from the GitHub release (in-payload "Download here", or the `images.json` URLs), derives `cmdline.txt` (root label) and `vram.txt` from the selected `.img`, and the patched initrd loop-mounts the `.img` from the internal NVMe storage (either the M.2 slot **or** the internal SSD — see [[M.2 Install]] for device details). No USB stick is required: the PS5 kernel ships the NVMe driver and shifted-GPT support, and `ps5-osinstall` (baked into every wrapped image) handles installation.

## Multi-part download

Large images (>2 GB) ship as ≤2 GB parts. The payload's "Download here" fetches all parts, concatenates them, and decompresses XZ in-payload to produce the raw `.img` bootable image.

**The only file you download is the `.img`.** All the other boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) and the install-time parameters are generated/managed by the payload from what you put in the WebUI:

- **Boot only** or **install to target** (internal M.2 / internal SSD) — the payload writes the matching `ps5.mode` / `ps5.target` / `ps5.size_gb` boot params;
- **Install size** (GB, `0` = image's natural size);
- **VRAM** (MiB, `0` = auto from the image);
- **Image** — the loader reads the ext4 root label from the selected `.img` and generates `root=LABEL=...` for it.

The patched initrd loop-mounts that `.img` at boot, so the OS is stored as a file and never gets cleared.

## Prerequisites

Before attempting USB-less boot, complete these steps:

1. Install the OS to internal storage via [[M.2 Install]].
2. Download the boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) — either from the release's `ps5-<distro>-boot.tar.gz` or extracted from the OS image's boot partition.
3. Upload everything to `/mnt/ext1/` using the WebUI file manager or FTP (port 21).

## How the payload searches

On boot, the payload looks for files in this order:

```
/mnt/ext1/          ← USB-less: uploaded via WebUI/FTP
/mnt/usb0/          ← First USB port
/mnt/usb1/          ← Second USB port
/mnt/usb2/          ← Third USB port
/mnt/usb3/          ← Fourth USB port
/mnt/usb*/PS5/Linux/ ← Subdirectory variants
```

If files exist in multiple locations, the first match wins. This means you can move from USB-only → USB-assisted → fully USB-less by simply copying files to `/mnt/ext1/` and leaving the USB unplugged on subsequent boots.

## Troubleshooting

- **"No files found"** — Make sure files are on a partition the PS5 can read (ext4, exFAT, or FAT32). The `/mnt/ext1/` path requires the internal storage to be mounted first; verify it's visible with `mount | grep ext1`.
- **OS not found after boot** — Check the `.img` filename in `cmdline.txt` matches the actual file on `/mnt/ext1/`. The label in `root=LABEL=...` must also match the image's root partition label.
- **WebUI "Download here" fails** — The PS5 must have network connectivity. Test with `ping 8.8.8.8` inside the booted system.