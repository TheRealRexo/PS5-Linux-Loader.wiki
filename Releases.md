# Releases

Each tagged release ships `ps5-linux-loader.elf`, the M.2 tools, wrapped OS images (`ps5-<distro>-os.img.xz`), boot tarballs (`ps5-<distro>-boot.tar.gz`), and `images.json` (latest `.img` download URLs).

## Multi-part images

Images >2 GB are split into ≤2 GB parts. GitHub caps per-asset size at 2 GiB − 1 bytes, so any `.img.xz` over that limit is split into consecutive byte chunks:

- `ps5-<distro>-os.img.xz` — part 1 (canonical name)
- `ps5-<distro>-os.img.xz.part2` — part 2
- `ps5-<distro>-os.img.xz.part3` — part 3, etc.

The payload's "Download here" button fetches all parts, concatenates them, and decompresses XZ in-payload to produce the raw `.img` bootable image. You never need to manually concatenate or decompress — the loader does it for you.

## What you download

**You only ever download the `.img`.** The release's boot tarballs / generated files are convenience artifacts — the payload itself generates the boot configuration from the WebUI settings and the selected image.