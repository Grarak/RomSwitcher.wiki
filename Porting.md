### Preposition
Every device is different, please try to adapt my assignments to your phone.

### Requirement
* Basic knowledge in sh/bash
* Create kernels images **WITHOUT** kitchens
* How ramdisks work
* How busybox works
* Compiling recoveries

### Recovery
Your first step is to compile the [RomSwitcher Recovery](https://github.com/Grarak/android_bootable_recovery) for your phone (I would recommend to use CyanogenMod's sources).
You may have to edit the [virtual keys picture](https://github.com/Grarak/android_bootable_recovery/blob/cm-11.0/res/images/virtual_keys.png) to avoid resolution problems. After compiling make a copy of the ramdisk of recovery (out/target/product/<device>/recovery).

Now you have to decide what boot method you want to use.

### **One Kernel**
Use one kernel that handles everything. This requires that your kernel supports all ROMs you want to multiboot.
### **Two Kernel**
### **Kexec Hardboot**