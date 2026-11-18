# Releases

Each tagged release ships `ps5-linux-loader.elf`, the M.2 tools, wrapped OS images (`ps5-<distro>-os.img.xz`), boot tarballs (`ps5-<distro>-boot.tar.gz`), and `images.json` (latest `.img` download URLs).

## Multi-part images

Images >2 GB are split into ≤2 GB parts. GitHub caps per-asset size at 2 GiB − 1 bytes, so any `.img.xz` over that limit is split into consecutive byte chunks:

- `ps5-<distro>-os.img.xz` — part 1 (canonical name)
- `ps5-<distro>-os.img.xz.part2` — part 2
- `ps5-<distro>-os.img.xz.part3` — part 3, etc.

The payload's "Download here" button fetches all parts, concatenates them, and decompresses XZ in-payload to produce the raw `.img` bootable image. You never need to manually concatenate or decompress — the loader does it for you.

## How the payload downloads

The payload embeds `images_manifest.h` (a build-time render of `tools/images.json`) with one entry per distro:

```c
struct image_entry {
    const char *name;       /* display name, e.g. Arch Linux */
    const char *img_url;    /* part-1 URL: <base>/ps5-<distro>-os.img.xz */
    int parts;              /* number of parts, 1 = single */
};
```

The WebUI renders a "Download here" button for each distro. When clicked, the form posts `url` + `parts` to `/download`; the handler builds `part 1` + `part 2` + ... URLs, downloads them to `/tmp/ps5_parts/`, and streams them through the vendored XZ decoder (`xzimg_decode`) into a raw `.img` in the target directory.

`base_url` in `images.json` is `https://github.com/<owner>/<repo>/releases/latest/download` — the `latest` tag resolves to the most recent release, so the payload always fetches the current image.

## What you download

**You only ever download the `.img`.** The release's boot tarballs / generated files are convenience artifacts — the payload itself generates the boot configuration from the WebUI settings and the selected image.