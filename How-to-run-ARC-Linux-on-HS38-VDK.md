# Run VDK with provided kernel and root filesystem

1. Make sure 32-bit libSDL is installed. On RedHat/CentOS/Fedora run: ```sudo {yum|dnf} install SDL.i686 -y```
2. Install latest VDK (as of writing latest is K-2015.06)
3. Go to VDK's root folder and:
  1. ```source setup.sh```
  2. ```export LD_LIBRARY_PATH=$PWD/libso-gcc-4.7.2:$PWD/InnoRuntime/Libraries/runtime/codebase/gcc-4.7.2```
4. Run VDK: ```./bin/vpm```, note it is required to run "vpm" binary from VDK's root folder but bot from "bin".

# Run VDK with modified kernel and/or root filesystem

## Replace provided kernel

1. Go to ```skins/ARC-Linux/ARCv2/```
2. Replace ```vmlinux{_smp}``` with your own kernel image.

Note that image may include initramfs (by default it doesn't) or may use external rootfs (by default), see below  how to replace it as well.

## Replace provided rootfs

1. Go to ```skins/ARC-Linux```
2. Replace ```rootfs.archs.ext2``` with your rootfs.

Note this is an image of ext2 filesystem but not ordinary .cpio