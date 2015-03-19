# Introduction
A minimal Designware ARC Linux system requires the following:

 * Linux kernel built for a specific ISA (ARCompact/ARCv2) and corresponding supported platform (SDP Boards, nSIM based virtual platform...)
 * rootfs (root file system) containing system libraries (libc, libm ...), system programs (init, shell ...) and utilities (mount, ls ...) which are executed after bootup
 * Host GNU tool-chain to generate one/both of the above from the corresponding sources: essentially to cross-compile anything to run for ARC on typical x86 host

ARC Linux is typically built with initramfs i.e. the rootfs embedded within kernel image at build time given the typical minimal boot environment. This is especially useful in following cases:
 * lack of external storage peripherals (which would otherwise host the rootfs file system)
 * lack of boot loader (which would otherwise notify kernel of the root fs continer/path)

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