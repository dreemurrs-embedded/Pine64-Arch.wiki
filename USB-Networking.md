USB Networking can be enabled by installing `danctnix-usb-tethering` and then enabling the `usb-tethering.service` on the phone's terminal:

```
$ sudo pacman -Sy danctnix-usb-tethering
$ sudo systemctl enable --now usb-tethering.service
```
If you plan on using SSH, [please see this wikipage](SSH).
