# Introduction
A minimal Designware ARC Linux system requires the following:

 * Linux kernel built for a specific ISA (ARCompact/ARCv2) and corresponding supported platform (SDP Boards, nSIM based virtual platform...)
 * rootfs (root file system) containing system libraries (libc, libm ...), system programs (init, shell ...) and utilities (mount, ls ...) which are executed after bootup
 * Host GNU tool-chain to generate one/both of the above from the corresponding sources: essentially to cross-compile anything to run for ARC on typical x86 host

ARC Linux is typically built with initramfs i.e. the rootfs embedded within kernel image at build time given the typical minimal boot environment. This is especially useful in following cases:
 * lack of external storage peripherals (which would otherwise host the rootfs file system)
 * lack of boot loader (which would otherwise notify kernel of the root fs continer/path)

There are two ways to build a Linux system for ARC Cores with GNU tools:
 1. using Buildroot
 2. manually

Buildroot is click-n-go system and recommended for new Linux users to  quickly try out ARC Linux, skipping lot of details under the hood. Manual build is opted by advanced users who need specific versions or build configurations of tool-chain, uClibc, kernel.

#Buildroot

Buildroot is an open source project (essentially set of smart Makefiles) that automates the process of (optionally) building a tool-chain, downloading and cross-compiling various packages (including the kernel) and combining those into a binary image which can be run on target.

To use buildroot, fetch its repository (upstream ARC support doesn't include the HS38 Processors yet, so this is @ ARC github)
```bash
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/buildroot.git
$ cd buildroot
$ make axs103_defconfig  # Configures system for AXS103 SDP FPGA board (single-core ARC HS CPU)
            OR
$ make axs103_smp_defconfig  # Configures system for AXS103 SDP FPGA board (multi-core ARC HS CPU)
            OR
$ make axs101_defconfig  # Configures system for ARC AXS101 SDP board: (ARC 770D CPU)
$ make
```
After build process is finished, kernel with built-in initramfs is generated at output/images/vmlinux.
For instance on not that up-to-date Quad-core i7 CPU full building takes about 15 minutes.
Note that buildroot also downloads tarballs with sources and this may take significantly longer compared to building itself if your internet connection is slow.

Still you may split download phase from building executing first following command that will download all tarballs that will be required for building: `make source`

And now when all archives with sources are in place execute simple `make` for building of everything.

# Manual Build

In this method the ARC Linux system components are built explicitly (or prebuilt versions are used).

## ARC GNU tool-chain
  1. Prebuilt toolchain (for xxx) can be downloaded from
  2. For building your own tool-chain refer to < URL of README.md >

Assuming tool-chain is installed at INSTALL_ROOT, add its bin folder to PATH
$ export PATH=/abs-path-to-gnu-tools/bin:$PATH

## Root file system (for use as initramfs)

Download the prebuilt rootfs from github:

For Linux for ARC HS38:
```bash
$ wget https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz
$ tar xzf arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz
```
For Linux for ARC 770D:
```bash
$ wget https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/ARC700/arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz
$ tar xzf arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz
```
(kernel .config file contains CONFIG_INITRAMFS_SOURCE)

## Linux kernel

You can run Linux kernel for DesignWare ARC Cores on following target systems:

 * nSIM OSCI Linux Virtual Platform (uses software simulation of target hardware) can run Linux for both ARC 770D and HS38
 * DesignWare ARC Software Development Platforms:
  * AXS101 can run Linux for ARC 770D
  * AXS103 can run Linux for ARC HS38

And these are steps for building Kernel:

 1. Change directory to the Linux directory: `$ cd $SRC_ROOT/linux`

 2. Configure Linux for desired target platform:<br>
  For AXS103 Software Development Platform: `$ make ARCH=arc axs103_defconfig`<br>
  For AXS101 Software Development Platform: `$ make ARCH=arc axs101_defconfig`<br>
  For Linux Virtual Platform for HS38: `$ make ARCH=arc nsimosci_hs_defconfig`<br>
  For Linux Virtual Platform for HS38x2: `$ make ARCH=arc nsimosci_hs_smp_defconfig`<br>
  For Linux Virtual Platform for ARC770D: `$ make ARCH=arc nsimosci_defconfig`<br>

 3. Now build Linux image: `$ make ARCH=arc`