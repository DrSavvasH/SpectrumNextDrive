# NextDrive for Nexus – USB storage through the Pi accelerator

I've been experimenting with the ZX Spectrum Next KS3 and its Raspberry Pi Zero W accelerator. I wanted to browse a large external USB game library from the Spectrum itself, rather than keep using a PC or a Linux terminal.

The result is NextDrive for Nexus, a small independent Python server that implements the file-listing and download protocol used by Nexus's existing Remote Next application. The original Nexus binaries remain unchanged.

On my KS3 with AlpineNext 0.5.8, I connected an exFAT USB stick reporting 2 TB, containing about 72 GB of retrocomputing files. I successfully browsed the folders in Nexus and downloaded a game directly to the Next's SD card. Games can then be opened with the normal local loaders. The Pi hosts the server; a PC is needed only for initial setup.

I'm sharing a community beta with the Python server, installer, optional automatic startup service, safe-disable script, tests and a detailed setup guide. The HTTP server has been tested on actual hardware; the new startup packaging and cold-boot persistence still need additional hardware testing. This is not a native NextZXOS drive or an automatic remote game launcher yet.

One hardware caveat: my accelerator occasionally failed to boot with the USB stick attached. Booting without the stick and inserting it after Linux started worked. A properly powered USB hub with upstream backfeed protection is the safer permanent arrangement; do not connect a second supply directly to an installed Pi accelerator.

The HTTP server is read-only and designed for a trusted local network. Please do not expose it to the Internet. No Nexus binaries or copyrighted game collections are included. Thanks to Shrek / MB Maniax for Nexus and to the Spectrum Next and AlpineNext developers.

I'd welcome reports from other Next owners, particularly cold-boot/persistence tests, different USB drives and hubs, and other Nexus versions. Please include hardware/software versions and any exact errors, without sharing passwords or personal files.

Savvas C Hirides, December 2026
