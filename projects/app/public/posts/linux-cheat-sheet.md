# Linux Cheat Sheet

## TL;DR

Helpful little Linux tools and how to use them.

## `rsync` your files between different devices

````shell
rsync -av --progress --delete /home/christian/NAS/public/ /run/media/christian/USB-250-GB/public
````

## `cryptsetup` to decrypt LUKS devices

````
sudo cryptsetup luksOpen UUID=<uuid> usb-mapper
sudo mount /dev/mapper/usb-mapper /mnt/usb-folder
````

## History

* 2026-12-09: Initial release.
