Welcome to the seclinux wiki!

Building U-Boot  
    seclinux/u-boot-2010.09  
    make CROSS_COMPILE=arm-none-eabi- distclean  
    make CROSS_COMPILE=arm-none-eabi- versatilepb_config  
    make CROSS_COMPILE=arm-none-eabi- all  
    Generates u-boot.bin  

Building Linux kernel    
    seclinux/linux-2.6.37.4   
    make ARCH=arm versatile_defconfig   
    make ARCH=arm menuconfig   
       Enable "Use the ARM EABI to compile the kernel"  
       Disable "Enable loadable module support"    
    make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- all  

Generating Flash Image
   * Copy u-boot.bin, rootfs.img.gz, zImage into one folder  to avoid providing complete & different paths
   * Execute createflashimg.sh script

Starting QEMU
     qemu-system-arm -M versatilepb -m 128M -kernel zImage -initrd rootfs.img.gz -append "root=/dev/ram mem=128M rdinit=/sbin/init" -serial stdio
