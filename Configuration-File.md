## Flags
The configuration contains informations for every device. For example: https://github.com/Grarak/grarak.github.io/blob/master/romswitcher/configuration/devices

You have to create a **devices section**.

> <devices></devices>

Then create a device specific line.

>\<ja3g version="2.1" roms="5" onekernel="1" rebootrecovery="1" installrecovery="1" download="\<download link>" />

@ Required
* @**\<ja3g** is the codename of the device (like jfltexx, hammerhead, etc.)
Example:

> \<ja3g >

* **version** I guess this explain itself
* @**roms** define count of ROMs
* **onekernel** use **ONE KERNEL** method (default is **TWO KERNELS**)
* **rebootrecovery** enable reboot to recovery
* **installrecovery** enable install recovery
* **manualboot** enable manualboot
* @**download** download installation files (a direct download link is required)
* **devnote** tell the users something (it will appear in the installation section)
* **kexechardboot** use kexec hardboot as boot method (default is **TWO KERNELS**) **DO NOT** use with **ONE KERNEL**
* **memmin** Required when using kexec hardboot
* **kernelbase** (only for kexec hardboot) after choosing a kernel for a ROM, RomSwitcher will compare base of the selected kernel to make sure it's compatible.
* **dtb** (only for kexec hardboot) use dtb for kexec hardboot