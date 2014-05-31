## Let's start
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

I think the rest of the script is pretty clear. After writing your own **init** script, create a symlink in root path of ramdisk. That symlink should link to /sbin/init. Please create it like this:

> ln -s sbin/init init

Now copy **init.rc** and **default.prop** from recovery ramdisk to **/res/recovery**. For example: https://github.com/Grarak/RomSwitcher-i9500/tree/master/boot.img-ramdisk/res/recovery

Copy https://github.com/Grarak/RomSwitcher-i9500/blob/master/boot.img-ramdisk/sbin/ext/mount_partitions.sh and https://github.com/Grarak/RomSwitcher-i9500/blob/master/boot.img-ramdisk/sbin/ext/romswitcher.sh to **/sbin/ext** as well.

The final step is to modify the ramdisk of your ROM. Open the init.*.rc file (usually it's init.<board>.rc) which mounts the partitions of your device and exec /sbin/ext/mount_partitions.sh after mounting the stab. For example:

> mount_all /fstab.universal5410

> **exec /sbin/ext/mount_partitions.sh**

> setprop ro.crypto.fuse_sdcard true

Actually that's it. You can test it by editing **/data/media/.rom**.

ROM 2
> echo 2 > /data/media/.rom