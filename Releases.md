# Releases

Each tagged release ships `ps5-linux-loader.elf`, the M.2 tools, wrapped OS images (`ps5-<distro>-os.img.xz`), and boot tarballs (`ps5-<distro>-boot.tar.gz`).

There is no in-payload download anymore. The OS image is transferred to the PS5 by the user (WebUI / FTP / USB), and the boot files come from the boot tarballs.

## Boot files

- Boot tarballs: `ps5-<distro>-boot.tar.gz` (bzImage, initrd.img, cmdline.txt, vram.txt; initrd patched to loop-mount the `.img` at boot).

## OS images

Wrapped OS images (`ps5-<distro>-os.img.xz`) are convenience artifacts: the user transfers the resulting `.img` to the PS5, and the payload derives the boot configuration from it.

## Multi-part images

Images >2 GB are split into ≤2 GB parts. GitHub caps per-asset size at 2 GiB − 1 bytes, so any `.img.xz` over that limit is split into consecutive byte chunks:

- `ps5-<distro>-os.img.xz` — part 1 (canonical name)
- `ps5-<distro>-os.img.xz.part2` — part 2
- `ps5-<distro>-os.img.xz.part3` — part 3, etc.

Users download the parts themselves and reassemble the `.img` if they want the raw image.
