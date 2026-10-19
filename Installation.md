# Installation

## 1. Configure the PS5

- `Settings` → `System` → `Power Saving` → `Features Available in Rest Mode` → **Supply Power to USB Ports = Always**
- `Settings` → `HDMI` → **Enable HDMI Device Link = off**
- Recommended: disable automatic updates and automatic error reporting.

## 2. Get and flash a Linux image

Download a pre-built image from [ps5-linux-image](https://github.com/ps5-linux/ps5-linux-image/releases/tag/latest) and unpack the `.xz`, then flash it to a USB drive (minimum 64 GB, external SSD recommended):

```bash
# find the device with lsblk / diskutil list
sudo dd if=ps5-ubuntu2604.img of=/dev/sdX bs=4M status=progress conv=fsync
```

The payload reads `bzImage`, `initrd.img` and `cmdline.txt` from the **USB root**, so keep those on the USB even if you store the OS image on the internal M.2 (see [[M.2 Install]]).

## 3. Plug the USB into the PS5

Supported boot ports: front bottom **Type-C** and rear **Type-A**. The front top Type-A is USB 2.0 (slower).

## 4. Send the payload

Run your **13.00 / 13.20 / 13.60** kernel exploit to reach a payload loader, then:

```bash
socat -t 99999999 - TCP:$PS5IP:9021 < ps5-linux-loader.elf
```

If successful the console enters **rest mode**. Wait for the orange LED to stop blinking and stay static, then press power to boot Linux. On success the **LED turns white**.

If it boots back into the PS5 OS you pressed the button too early or rest-mode features are not enabled. If it freezes instead of entering rest mode, disable any incompatible HEN/kstuff.

## Next

- Optionally set up a WebUI-driven flow: [[WebUI and FTP]].
- Optionally install the OS to the internal M.2: [[M.2 Install]].
