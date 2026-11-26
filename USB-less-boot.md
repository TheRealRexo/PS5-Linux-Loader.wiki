# USB-less boot

The payload no longer downloads anything. The OS image is transferred to the PS5 by the user — via the WebUI upload, anonymous FTP (port 21), or a USB stick — and the boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) are found automatically.

The patched initrd loop-mounts the `.img` from the internal NVMe storage (either the M.2 slot **or** the internal SSD — see [[M.2 Install]] for device details). No USB stick is required: the PS5 kernel ships the NVMe driver and shifted-GPT support, and `ps5-osinstall` (baked into every wrapped image) handles installation.

## Boot files and image

- Transfer the OS `.img` to the PS5 (FTP / WebUI / USB) and pick it plus the boot target (internal M.2 / internal SSD / USB port) in the WebUI, or place the boot files yourself and boot directly.
- The payload writes the matching `ps5.mode` / `ps5.target` / `ps5.size_gb` boot params and sets VRAM from the image (or the WebUI setting).

## How the payload searches

On boot, the payload looks for the boot files in this order, each folder being searched together with its subfolders:

```
/mnt/                  ← every folder under it: /mnt/usb0/, /mnt/usb0/PS5/Linux/,
                        /mnt/ext1/, an M.2 SSD mounted elsewhere, anything else
                        the console mounted
/data/                ← PS5 internal storage (/data/, /data/PS5/Linux/, …)
```

If files exist in multiple locations, the first match wins.

## Prerequisites

Before attempting USB-less boot, complete these steps:

1. Install the OS to internal storage via [[M.2 Install]].
2. Transfer the boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) — either from the release's `ps5-<distro>-boot.tar.gz` or extracted from an OS image's boot partition.
3. Upload everything to `/mnt/ext1/` (or `/data/`) using the WebUI file manager or FTP (port 21).

## Troubleshooting

- **"No files found"** — Make sure files are on a partition the PS5 can read (ext4, exFAT, or FAT32). The `/mnt/ext1/` path requires the internal storage to be mounted first; verify it's visible with `mount | grep ext1`.
- **OS not found after boot** — Check the `.img` filename in `cmdline.txt` matches the actual file on the boot path. The label in `root=LABEL=...` must also match the image's root partition label.
- **WebUI file manager** — list / upload / delete files in any of the search paths (`/mnt/...` or `/data/`).
