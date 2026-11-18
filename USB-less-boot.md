# USB-less boot

The payload downloads the OS image directly from the GitHub release (in-payload "Download here", or the `images.json` URLs), derives `cmdline.txt` (root label) and `vram.txt` from the selected `.img`, and the patched initrd loop-mounts the `.img` from the M.2/internal SSD. No USB stick is required: the PS5 kernel ships the NVMe driver and shifted-GPT support, and `ps5-osinstall` (baked into every wrapped image) handles installation.

## Multi-part download

Large images (>2 GB) ship as ≤2 GB parts. The payload's "Download here" fetches all parts, concatenates them, and decompresses XZ in-payload to produce the raw `.img` bootable image.

**The only file you download is the `.img`.** All the other boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) and the install-time parameters are generated/managed by the payload from what you put in the WebUI:

- **Boot only** or **install to target** (USB port / internal M.2) — the payload writes the matching `ps5.mode` / `ps5.target` / `ps5.size_gb` boot params;
- **Install size** (GB, `0` = image's natural size);
- **VRAM** (MiB, `0` = auto from the image);
- **Image** — the loader reads the ext4 root label from the selected `.img` and generates `root=LABEL=...` for it.

The patched initrd loop-mounts that `.img` at boot, so the OS is stored as a file and never gets cleared.