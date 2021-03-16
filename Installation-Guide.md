This document guides the user how to install Arch ARM/DanctNIX on their PinePhone (or PineTab).

# Obtaining the disk image
You can download the latest image from the [Releases](https://github.com/dreemurrs-embedded/Pine64-Arch/releases) section, make sure you pick the correct image for the target device.

**The barebone image only contains a bare minimal setup of Arch with only TTY, do not select this unless you know what you're doing. However, if you choose to do so please check out this [page](https://github.com/dreemurrs-embedded/Pine64-Arch/wiki/Barebone-Image-Quick-Start) after you flashed the image.**

Once downloaded, extract it from the archive using unxz or another tool of your choice.
```
sid@tablet-chan ~/Downloads> unxz archlinux-pinephone-phosh-20210214.img.xz
```

# Write the disk image

This page from [Pine64 Wiki](https://wiki.pine64.org/index.php/PinePhone_Installation_Instructions#Installation_to_eMMC_.28Optional.29) contains information on how to flash the image.

Once you have done that, power on your PinePhone.

You'll see a large amount of text scroll by as the OS resizes the rootfs to fill the entire disk, this might take a while:
```
fmigrate_block: 561 Migrate node block (X) -> (y)
``` 
**NOTE: Do not power off/reboot or press the power button while it is resizing or you could end up with a corrupted OS.**

If all went well, you should be booted to Arch Linux.

# Post install
### Default PIN & how to change it
The default PIN to login is 123456.

It is recommended to change this PIN number. To do so (TODO)