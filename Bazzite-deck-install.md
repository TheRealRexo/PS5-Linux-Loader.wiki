# Bazzite (Deck) Install

## 1. Configure the PS5

- `Settings` → `System` → `Power Saving` → `Features Available in Rest Mode` → **Supply Power to USB Ports = Always**
- `Settings` → `HDMI` → **Enable HDMI Device Link = off**
- Recommended: disable automatic updates and automatic error reporting.

## 2. Get the Bazzite (Deck) OS image

The payload's "Download here" button fetches the Bazzite (Deck) image (**3 parts**: `ps5-bazzite-deck-os.img.xz` + `ps5-bazzite-deck-os.img.xz.part2` + `ps5-bazzite-deck-os.img.xz.part3`), concatenates them, and decompresses XZ in-payload to produce the raw `.img` bootable image.

Alternatively, download the parts from the release assets, or let the payload fetch it from `images.json`.

## 3. Plug the USB into the PS5

Supported boot ports: front bottom **Type-C** and rear **Type-A**. The front top Type-A is USB 2.0 (slower).

## 4. Send the payload

Run your **13.00 / 13.20 / 13.40 / 13.42 / 13.60** kernel exploit to reach a payload loader, then:

```bash
socat -t 99999999 - TCP:$PS5IP:9021 < ps5-linux-loader.elf
```

If successful the console enters **rest mode**. Wait for the orange LED to stop blinking and stay static, then press power to boot Linux. On success the **LED turns white**.

If it boots back into the PS5 OS you pressed the button too early or rest-mode features are not enabled. If it freezes instead of entering rest mode, disable any incompatible HEN/kstuff.

## Next

- Optionally set up a WebUI-driven flow: [[WebUI and FTP]].
- Optionally install the OS to the internal M.2: [[M.2 Install]].
- For USB-less boot (OS on internal M.2): continue to [[USB-less boot]].