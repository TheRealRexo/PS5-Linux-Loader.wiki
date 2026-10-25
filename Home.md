# PS5-Linux-Loader

## USB-less boot

The payload downloads the OS image directly from the R2 mirror (in-payload "Download here"), derives `cmdline.txt` (root label) and `vram.txt` from the selected `.img`, and the patched initrd loop-mounts the `.img` from the M.2. No USB stick is required: the PS5 kernel ships the NVMe driver and shifted-GPT support, and `ps5-osinstall` (baked into every wrapped image) handles installation.

A fork of [ps5-linux/ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader) that boots Linux on **rest-mode resume** by defeating the PS5 hypervisor. This fork supports firmware **13.00 / 13.20 / 13.60** and adds a built-in **WebUI + anonymous FTP server** plus **internal-M.2 `.img` install tools**.

- Repository: https://github.com/TheRealRexo/PS5-Linux-Loader
- Based on upstream + the 13.60 Fix (#46), with the 13.xx firmware path restored.

## Firmware at a glance

| Firmware | Status |
| --- | --- |
| 13.60 | ✅ Tested |
| 13.20 | ⚠️ Untested |
| 13.00 | ⚠️ Untested |

## Pages

- [[Installation]] — flash a USB image and send the payload
- [[Firmware Support]] — supported firmwares and how support works
- [[WebUI and FTP]] — manage images on the console
- [[M.2 Install]] — store the OS as a `.img` on the internal SSD
- [[Building from Source]]
- [[Troubleshooting]]
- [[FAQ]]


## USB-free boot

Boot files and the `.img` can both live on the internal M.2 (`/mnt/ext1`); no USB required. See M.2-Install.
