### Preposition
Every device is different, please try to adapt my assignments to your phone.
This guide is for devices with separated boot and recovery partition!

**FOR XPERIA**
Sony has one partition for boot and recovery. In this case you just have to unpack ramdisk.cpio inside the boot.img and edit it.

### Requirement
* Basic knowledge in sh/bash
* Create kernels images **WITHOUT** kitchens
* How ramdisks work
* How busybox works
* Compiling recoveries

### Recovery
Your first step is to compile the [RomSwitcher Recovery](https://github.com/Grarak/android_bootable_recovery) for your phone (I would recommend to use CyanogenMod's sources).
You may have to edit the [virtual keys picture](https://github.com/Grarak/android_bootable_recovery/blob/cm-11.0/res/images/virtual_keys.png) to avoid resolution problems. After compiling make a copy of the ramdisk of recovery (out/target/product/\<device>/recovery).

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

### Let's start
Make a list of all ROMs you want to support and compare all ramdisks of kernels which are used in those ROM's. Then try to create different folders for all ramdisks which are different to each other. For example: https://github.com/Grarak/RomSwitcher-i9500/tree/master/boot.img-ramdisk/res

As you can see I created different folder for AOSP and SEC ROMs, however, only files which are located in the root of the ramdisk belong in those folders.

Now merge the ramdisks of your compiled recovery and your boot ramdisk.
* **/res** images, keys and also move the etc of recovery ramdisk in there (explanation later)
* **/sbin** replace entire sbin folder with recovery one
* **/tmp** create it

Then create an **init** script in /sbin folder. For example: https://github.com/Grarak/RomSwitcher-i9500/blob/master/boot.img-ramdisk/sbin/init

The first line of this script is to define the busybox location which is /sbin/busybox (copied from recovery ramdisk) (you can move busybox anywhere you want to). The next line where you have to pay attention is the one with mknod and mount command. These lines initialize the partitions of your phone. We need /system and /data partition.

> mknod /dev/block/mmcblk0p9 b x y

You can get x y from /proc/partitions or install [Partition Table](https://play.google.com/store/apps/details?id=com.cls.partition)

The next line which could confuse you is this:

> **if grep -q bootmode=2 /proc/cmdline || [ -e /data/media/rebootrs ]; then**

> rm -f /data/media/rebootrs

> mv -f /res/etc /

> mv -f /res/aosp44/* /

> mv -f /res/recovery/* /

> out

> fi

RomSwitcher will use you kernel image to overwrite the recovery partition, but we have to know when the device wants to boot to recovery, otherwise it will boot up normally. Usually every device define in cmdline a flag which indicate to boot to recovery. In my case it's **bootmode=2**, however, it's different in specific SoCs. For example:

**Exynos**: bootmode=2

**Snapdragon**: androidboot.boot_recovery=1

Nexus devices doesn't support that, so we can only reboot to recovery without overwriting the recovery partition. **[ -e /data/media/rebootrs ]**

I think the rest of the script is pretty clear. After writing your own **init** script, create a symlink in root path of ramdisk. That symlink should link to /sbin/init. Please create it like this:

> ln -s sbin/init init

Now copy **init.rc** and **default.prop** from recovery ramdisk to **/res/recovery**. For example: https://github.com/Grarak/RomSwitcher-i9500/tree/master/boot.img-ramdisk/res/recovery

Copy https://github.com/Grarak/RomSwitcher-i9500/blob/master/boot.img-ramdisk/sbin/ext/mount_partitions.sh and https://github.com/Grarak/RomSwitcher-i9500/blob/master/boot.img-ramdisk/sbin/ext/romswitcher.sh to **/sbin/ext** as well.

The final step is to modify the ramdisk of your ROM. Open the init.*.rc file (usually it's init.<board>.rc) which mounts the partitions of your device and exec /sbin/ext/mount_partitions.sh after mounting the stab. For example:

> mount_all /fstab.universal5410

> **exec /sbin/ext/mount_partitions.sh**

> setprop ro.crypto.fuse_sdcard true

Actually that's it.

Now testing it. Download the RomSwitcher app and edit the configuration file (/sdcard/romswitcher/configuration.xml) for your device.
See here how to edit that file: https://github.com/Grarak/RomSwitcher/wiki/Configuration-File

After you setted up the configuration file and everything is working, packing your kernels.

**ONE KERNEL**
Just compress your boot.img as a zip and create a version file in /sbin/version. This will define the current version of your mod.

**TWO KERNELS**
Rename your boot.img to second.img and create a version too, then compress both into a zip.

**KEXEC HARDBOOT**
Same as **TWO KERNELS** just don't rename your boot.img.

Upload your ZIP file and send me a pull request on Github.