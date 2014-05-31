## Let's start
Make a list of all ROMs you want to support and compare all ramdisks of kernels which are used in those ROM's. Then try to create different folders for all ramdisks which are different to each other. For example: https://github.com/Grarak/RomSwitcher-i9500/tree/master/boot.img-ramdisk/res

As you can see I created different folder for AOSP and SEC ROMs, however, only files which are located in the root of the ramdisk belong in those folders.

Now merge the ramdisks of your compiled recovery and your boot ramdisk.
* **/res** images, keys and also move the etc of recovery ramdisk in there (explanation later)
* **/sbin** replace entire sbin folder with recovery one
* **/tmp** create it