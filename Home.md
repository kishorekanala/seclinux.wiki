Welcome to the seclinux wiki!

Generating Flash Image
   * Copy u-boot.bin, rootfs.img.gz, zImage into one folder  to avoid providing complete & different paths
   * Execute createflashimg.sh script

Starting QEMU
     qemu-system-arm -M versatilepb -m 128M -kernel zImage -initrd rootfs.img.gz -append "root=/dev/ram mem=128M rdinit=/sbin/init" -serial stdio
