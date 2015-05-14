# Introduction
A minimal Designware ARC Linux system involves the following:

 1. Linux kernel built for a specific core (ARC700 or HS38x) and a corresponding supported board/platform (FPGA Boards:AXS101, AXS103; nSIM based simulation platform...)
 2. rootfs (root file system) containing system libraries (libc.so, libm.so ...), system programs (init, shell ...) and utilities (mount, ls ...) which are executed after bootup
 3. Host GNU toolchain to generate one/both of the above from the corresponding sources: essentially to cross-compile anything to run for ARC on typical x86 host

Typically Root file system is hosted on a persistent storage media such as SD Card or Disk or network share. However to reduce external dependencies specially in simulation environments, and to quickly get started, we will build ARC Linux with an initramfs (CONFIG_INITRAMFS_SOURCE) where the rootfs is embedded within kernel image at build time.

Typically embedded systems use a bootloader which we will avoid here for the sake of simplicity (although u-boot is well supported for both ARC cores).

# Prerequisites
(A). This document assumes a Linux host (even if it is a VM such as VirtualBox/VMware Player) or a server
(B). We will not be covering how to generate the rootfs. Busybox based prebuilt rootfs can be download from github. 

For Linux for ARC HS38:
```bash
$ wget --no-check-certificate https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz
$ tar -jxvf arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz   # generates directory arc_initramfs_hs
```
For Linux for ARC 770D:
```bash
$ wget --no-check-certificate https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/ARC700/arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz
$ tar -jxvf arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz  # generates directory arc_initramfs
```

(C). ARC GNU toolchain
  * Prebuilt toolchains can be downloaded from [https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases)
  * For Synopsys engineers, doing this exercise on Farm Machines in US01, tools are available as modules
```bash
$ module avail arc_gnu
----------------- /global/etc/modulefiles/freeware/opensource --------------------------------------
arc_gnu/2014.12-elf32(default) arc_gnu/2014.12-linux-arc700   arc_gnu/2014.12-linux-archs
```
  * For building your own tool-chain refer to [https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-2014.12/README.md](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-2014.12/README.md)

(D). Assuming toolchain is installed at INSTALL_ROOT, add its bin folder to PATH
$ export PATH=/abs-path-to-gnu-tools/bin:$PATH

# Linux kernel build

(A) Getting kernel sources and/or building them might require some additional packages such as git, make, ncurses-devel to be installed on Host machine. This might vary for host distro (RedHat or Debain based)

(B) ARC Linux kernel sources
Although ARC Linux is supported in upstream kernel repository maintained by Linus Torvalds (https://www.kernel.org/), as of this writing (May 2015), only ARC700 cores are supported. so get the kernel hosted at SNPS github site.

* Using git to get kernel repository
```bash
$ git clone https://github.com/foss-for-synopsys-dwc-arc-processors/linux.git
$ cd linux ; git checkout -t -b arc-3.18 origin/arc-3.18
```
(B) 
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