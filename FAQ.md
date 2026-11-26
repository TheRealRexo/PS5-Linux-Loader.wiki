# FAQ

- **Which firmwares work?** The payload accepts 3.00–7.61, 11.60, 12.xx, and 13.00/13.20/13.40/13.42/13.60 (Phat/Slim); 13.60 (Pro). Only 13.xx firmwares support this fork's features (M.2 install, USB-less boot, in-payload downloads, WebUI/FTP). 13.60 is tested on hardware; the other 13.xx firmwares are restored from upstream and untested on this fork's features.
- **Will >= 14.00 firmwares be supported?** Not by this payload.
- **Can I dual-boot Linux and the PS5 OS?** Not simultaneously — this is a soft-mod; re-run the exploit to boot Linux.
- **Can I keep using my PS5 normally?** Yes. The exploit is in-memory and does not modify the PS5 OS.
- **After reboot I get a "Repairing" / "Your PS5 wasn't turned off properly" screen — is that normal?** Yes, and it's harmless.
- **Do I still need the USB if the OS is on the M.2?** Only until you move the boot files (`bzImage`, `initrd.img`, `cmdline.txt`, `vram.txt`) onto `/mnt/ext1/` or the data partition — then you can boot USB-less.
- **Does the FTDI/FTP port need a password?** No, the FTP server is anonymous.
- **Why did "Download here" fail on my phone?** Make sure your browser can access the PS5's IP on port 8080. The download button triggers an in-payload HTTP request from the PS5 itself (not your browser) — the page simply shows "Download complete" or "Download failed" depending on whether the PS5 could reach the release asset. If it failed, the issue is usually a firewall or network connectivity problem between the PS5 and GitHub.
- **Is there auto-boot?** No. The WebUI waits for you to configure options and click "Boot Linux." It times out after 5 minutes and loops back, waiting again.

See [[Troubleshooting]] for boot issues.