**1. BIOS (Basic Input Output System)**
* Performs system integrity checks (post-power on self test)
* Searches, loads, and executes the boot loader program
* Guide the MBR in the device and transfer control to it

**2. MBR (Master boot record)**
* It is located in the first sector of the bootable disk: /dev/sda or /dev/hda
* MBR is 512 bytes in size
* {PRIMARY BOOT LOADER: 446 BYTES, PARTITION TABLE: 64 BYTES, MBR: 2 BYTES}
* It contains information about the bootloader

**3. GRUB (Grand Unified Bootloader)**
* If you have multiple kernel images installed on your system, you can choose which one to be executed
* GRUB displays a splash screen, waits for few seconds, if you don't enter anything, it loads the default kernel image as specified in the grub configuration file
* GRUB configuration file is located on /boot/grub/grub.conf and it contains kernel and initrd image
* Find the kernel and load it in the memory
* Pass kernel parameters
* Create initrd img or initramfs

**4. KERNEL**
* Kernel mounts the root file system in read only mode as specified in the /boot/grub/grub.conf file.
* Once kernel starts its operation, the first thing it does is executing /sbin/init process
* initrd is used by kernel as temporary root file system until kernel mounts the root file system

**5. INIT**
* Looks at the /etc/inittab file to decide the Linux run level
* Run level decides which initial programs are loaded at startup
* Following are the available run levels:
  - 0: HALT
  - 1: Single User Mode
  - 2: Multiuser, without NFS
  - 3: Full multiuser mode
  - 4: Unused
  - 5: X11
  - 6: Reboot
* mount the root file system in read/write mode

**6. RUN LEVELS**
* Depending on your init level setting, the system will execute the programs from one of the following directories.
  - Run level 0 - /etc/rc.d/rc0.d/
  - Run level 1 - /etc/rc.d/rc1.d/
  - Run level 2 - /etc/rc.d/rc2.d/
  - Run level 3 - /etc/rc.d/rc3.d/
  - Run level 4 - /etc/rc.d/rc4.d/
  - Run level 5 - /etc/rc.d/rc5.d/
  - Run level 6 - /etc/rc.d/rc6.d/
* Under the /etc/rc.d/rc*.d/ directories, you would see programs that start with S and K.
* Program starts with S are used during Startup. S for startup.
* Program starts with K are used during shutdown. K for kill.