## Flags
The configuration contains informations for every device. For example: https://github.com/Grarak/grarak.github.io/blob/master/romswitcher/configuration/devices

You have to create a **devices section**.

> <devices></devices>

Then create a device specific line.

>\<ja3g version="2.1" roms="5" onekernel="1" rebootrecovery="1" installrecovery="1" download="\<download link>" />

@ == Required
* @**\<ja3g** is the codename of the device (like jfltexx, hammerhead, etc.)

> \<ja3g >

* **version** I guess this explain itself

> version="2.10beta"

* @**roms** define count of ROMs

> roms="100"

* **onekernel** use **ONE KERNEL** method (default is **TWO KERNELS**)

> onekernel="1"

* **rebootrecovery** enable reboot to recovery

> rebootrecovery="1"

* **installrecovery** enable install recovery

> installrecovery="1"

* **manualboot** enable manualboot

> manualboot="1"

* @**download** download installation files (a direct download link is required)

> download="\<direct downloadlink>"

* **bootpartition** define boot partition

> bootpartition="/dev/block/mmcblk0p9"

* **recoverypartition** define recovery partition

> recoverypartition="/dev/block/mmcblk0p10"

* **devnote** tell the users something (it will appear in the installation section)

> devnote="This is a test\nAlso next line is supported"

* **kexechardboot** use kexec hardboot as boot method (default is **TWO KERNELS**) **DO NOT** use with **ONE KERNEL**

> kexechardboot="1"

* **memmin** Required when using kexec hardboot

> memmin="0x85000000"

* **kernelbase** (only for kexec hardboot) after choosing a kernel for a ROM, RomSwitcher will compare base of the selected kernel to make sure it's compatible.

> kernelbase="0x80200000"

* **dtb** (only for kexec hardboot) use dtb for kexec hardboot

> dtb="1"