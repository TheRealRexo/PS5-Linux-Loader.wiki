# PS5-Linux-Loader

## USB-less boot

The OS image is transferred to the PS5 by the user — via the WebUI upload, anonymous FTP (port 21), or a USB stick — there is no in-payload download anymore. The payload looks for the boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) in every folder under `/mnt/` (USB slots, `/mnt/usbN/PS5/Linux/`, an M.2 SSD at `/mnt/ext1/`, …) and in `/data/` (PS5 internal storage), searches subfolders recursively, derives `cmdline.txt` (root label) and `vram.txt` from the selected `.img`, and the patched initrd loop-mounts the `.img` from the M.2. No USB stick is required: the PS5 kernel ships the NVMe driver and shifted-GPT support, and `ps5-osinstall` (baked into every wrapped image) handles installation.

A **firmware-13.xx** fork of the official [ps5-linux/ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader) that boots Linux on **rest-mode resume** by defeating the PS5 hypervisor.

This fork is based on the 13.60 Fix (#46) merge and re-adds the multi-firmware 13.xx path, so it supports **13.00, 13.20, 13.40, 13.42 and 13.60**. On top of the upstream payload it adds a built-in **WebUI + anonymous FTP server** for managing Linux images, and a set of **M.2 install tools** that store the OS as a single `.img` file on the internal SSD.

**Credit / provenance.** The exploit, HV and Linux-boot logic is the upstream work of the ps5-linux authors (see Credits). This fork packages it, restores the 13.xx firmware path, and layers the WebUI/FTP/M.2 tooling on top.

## Firmware

| Model | Supported firmwares | M.2 |
|-------|---------------------|-----|
| PS5 Phat & Slim | 3.00–7.61 · 11.60 · 12.xx · 13.00, 13.20, 13.40, 13.42, 13.60 | Yes (except 3.xx; 11.60 untested) |
| PS5 Pro | 13.60 | Yes |

Support for 1.xx / 2.xx may come later. You cannot downgrade firmware.

## Firmware detail

All firmwares supported by the payload are listed in the table above. Below is the status of each **13.xx** firmware specifically — these are the only firmwares where this fork's exploit path, HV defeat, and all REXO features (M.2 install, USB-less boot, WebUI/FTP) are available.

| Firmware | Status | Notes |
|---|---|---|
| 13.60 | ✅ Tested | Developed and verified on hardware (PS5 Phat & Slim). |
| 13.42 | ⚠️ Untested | Offsets + 13xx shellcode restored from upstream. |
| 13.40 | ⚠️ Untested | Offsets + 13xx shellcode restored from upstream. |
| 13.20 | ⚠️ Untested | Offsets + 13xx shellcode restored from upstream. |
| 13.00 | ⚠️ Untested | Offsets + 13xx shellcode restored from upstream. |

Any other firmware is refused by the payload for the 13.xx exploit path.

**Only 13.xx firmwares support this fork's features:** M.2 install tools, USB-less boot, and the WebUI/FTP server. Older firmwares (3.00–7.61, 11.60, 12.xx) can still boot Linux through separate upstream exploit paths, but without these features.

## What's new in this fork

- Multi-firmware 13.xx support (13.00 / 13.20 / 13.40 / 13.42 / 13.60).
- Built-in WebUI on port 8080 (**no auto-boot** — click Boot Linux when ready) + anonymous FTP on port 21.
- OS-image picker, boot/install target selector, install-size field, VRAM setting.
- File manager (list / upload / delete) including `/mnt/ext1` for USB-free setups.
- Hardware / driver support table.
- M.2 install tools: `m2_init`, `ps5-osinstall`, `ps5-osexec`.
- Loop-mounted `.img` boot via patched initrd (BLKRRPART rescan).

## Quick start

See [Installation](Installation) and [M.2-Install](M.2-Install) wiki pages.

## Releases

Each tagged release ships `ps5-linux-loader.elf`, the M.2 tools, wrapped OS images (`ps5-<distro>-os.img.xz`), boot tarballs (`ps5-<distro>-boot.tar.gz`).

Boot files for USB-free setups (bzImage, initrd.img, cmdline.txt, vram.txt) come from the boot tarballs; the user transfers the `.img` themselves via FTP / WebUI / USB.

## Credits

See [Credits](Credits).