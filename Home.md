Welcome to the seclinux wiki!

This is tried on Ubuntu 14.04 (Trusty)

Building U-Boot  
    seclinux/u-boot-2010.09  
    make CROSS_COMPILE=arm-none-eabi- distclean  
    make CROSS_COMPILE=arm-none-eabi- versatilepb_config 
        OR
    make CROSS_COMPILE=arm-none-eabi- vexpress_ca9x4_defconfig 
    make CROSS_COMPILE=arm-none-eabi- all  
    Generates u-boot.bin  

Building Linux kernel    
    seclinux/linux-2.6.37.4   
    make ARCH=arm versatile_defconfig   
    make ARCH=arm menuconfig   
       Enable "Use the ARM EABI to compile the kernel"  
       Disable "Enable loadable module support"    
    make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- all  

Building Busybox    
    seclinux/busybox-1.23.2       
    make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- defconfig     
    make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- menuconfig   
       Enable "Build BusyBox as a static binary (no shared libs)"    
   make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- install       
   
   cd _install     
    mkdir dev proc sys    
    mkdir etc   
    mkdir etc/init.d   
    vi etc/init.d/rcS
      copy the following contents into /etc/init.d/rcS file and save   
      #!bin/sh   
      mount -t proc none /proc   
      mount -t sysfs none /sys   
      echo /sbin/mdev > /proc/sys/kernel/hotplug   
      /sbin/mdev -s   
   
    chmod +x /etc/init.d/rcS
     
cd _install    
find . | cpio -o --format=newc > ../rootfs.img    
cd ..    
gzip -c rootfs.img > rootfs.img.gz   

Generating Flash Image
   * Copy u-boot.bin, rootfs.img.gz, zImage into one folder  to avoid providing complete & different paths
   * Execute createflashimg.sh script


Building QEMU    
   seclinux/qemu-2.4.0.1    
   ./configure --prefix=/opt/qemu     
   make    
   sudo make install    

Starting QEMU
     qemu-system-arm -M versatilepb -m 128M -kernel zImage -initrd rootfs.img.gz -append "root=/dev/ram mem=128M rdinit=/sbin/init" -serial stdio   
        OR    
     qemu-system-arm -M versatilepb -m 128M -kernel flash.bin -serial stdio

https://learningfromyoublog.wordpress.com/2016/04/05/131/