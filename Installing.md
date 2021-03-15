### To install DanctNIX to your PinePhone:

1) Download the latest version from the [Releases](https://github.com/dreemurrs-embedded/Pine64-Arch/releases) section as an img.xz file.
2) Extract it from the archive using unxz or another tool of your choice.
```
sid@tablet-chan ~/Downloads> unxz archlinux-pinephone-phosh-20210214.img.xz
```
3) Write the image to your SD card / eMMC storage using `dd` or GNOME Disks, or another tool of your choice. Instructions for using dd are provided.
```
sid@tablet-chan ~/Downloads> sudo dd if=Downloads/archlinux-pinephone-phosh-20210214.img of=/dev/sdX bs=1M status=progress
```
In the above:
- replace `archlinux-pinephone-phosh-20210214.img` with whatever your .img file is called. `if` stands for "input file".
- replace `sdX` with the storage device corresponding to your SD card or eMMC. `of` stands for "output file".
Be SURE that the device you supply is the SD card - dd WILL overwrite your hard drive if you supply the wrong device.
#### WARNING: DO NOT FLASH THE eMMC ON THE PINEPHONE WHILE YOU HAVE BOOTED FROM IT!
Flashing the eMMC while booted from the SD card (either into [Jumpdrive](https://github.com/dreemurrs-embedded/Jumpdrive), or into another distro which you are using to flash the eMMC) is okay, though.

4) Place the SD card into your PinePhone (make sure you put it in the top slot, and not accidentally into the SIM slot). If using Jumpdrive to flash the eMMC, power down your phone and remove the Jumpdrive SD card to boot from eMMC.
5) Power on your PinePhone. You'll see a large amount of text scroll by as the OS resizes the partitions to fill the eMMC/SD storage. **DO NOT TOUCH THE POWER BUTTON DURING THIS PHASE! LET IT FINISH EVEN IF IT LOOKS SCARY AND TAKES A LONG TIME.** If all went well, you should see the splash screen, and in a little while, the Phosh lock screen. Default password is `123456`.