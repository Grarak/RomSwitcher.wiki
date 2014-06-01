## Preposition
Every device is different, please try to adapt my assignments to your phone.

## Requirement
* Basic knowledge in sh/bash
* Create kernels images **WITHOUT** kitchens
* How ramdisks work
* How busybox works
* Compiling recoveries

## Recovery
Your first step is to compile the [RomSwitcher Recovery](https://github.com/Grarak/android_bootable_recovery) for your phone (I would recommend to use CyanogenMod's sources).
You may have to edit the [virtual keys picture](https://github.com/Grarak/android_bootable_recovery/blob/cm-11.0/res/images/virtual_keys.png) to avoid resolution problems. After compiling make a copy of the ramdisk of recovery (out/target/product/<device>/recovery).

TIP: You can decide you many ROMs you want. Default is 5.

> \#define ROMS 5

Now you have to decide what boot method you want to use.

**ONE KERNEL**

Use one kernel that handles everything. This requires that your kernel supports all ROMs you want to multi boot.

**TWO KERNELS**

That's the easiest method to multiboot your device. You just have to create one kernel which handles all separated ROMs (ROM 2, ROM 3, ROM 4, etc.). But why it's called **TWO KERNELS**? Actually your own created kernel image is the second kernel. The first kernel, which RomSwitcher will grab for you, is only the kernel of the default/first ROM. Everything you switch between separated ROMs and default ROM RomSwitcher will overwrite your boot partition. You should use this method if your default ROM and separated ROMs require different kernels.

**KEXEC HARDBOOT**

It's the same as **TWO KERNELS** way. Only difference is that RomSwitcher will use kexec hardboot to switch between kernels. The user has also the choice to use a different kernel for each separated ROM.

You made a decision? Then let's start! This guide is for all three methods, but pay attention which zImage and ramdisk you choose!

**ONE KERNEL**: zImage and ramdisk, both must support all ROMs.

**TWO KERNELS**: zImage and ramdisk, both must support all separated ROMs (ROM 2, ROM 3, ROM 4, etc.).

**KEXEC HARDBOOT**: zImage must support default ROM and ramdisk must support all ROMs.