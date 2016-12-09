# (A) Introduction
A minimal Designware ARC Linux system is comprised of the following components:

 1. Linux kernel built for a specific core (ARC770D or HS38x) and the corresponding supported board/platform
  * nSIM OSCI Linux Virtual Platform (VP) for both ARC770D and HS38
  * DesignWare ARC FPGA Software Development Platforms (SDP): AXS101 (ARC 770D based), AXS103 (HS38x based)
 2. rootfs (root file system) containing system libraries (libc.so, libm.so ...), system programs (init, shell ...) and utilities (mount, ls ...) which are executed after bootup
 3. Host GNU toolchain to generate one/both of the above from the corresponding sources: essentially to cross-compile anything to run for ARC on typical x86 host

Typically Root file system is hosted on a persistent storage media such as SD Card or Disk or network share. However to reduce external dependencies, especially in simulation environments, and to quickly get started, we will build ARC Linux with an initramfs (CONFIG_INITRAMFS_SOURCE) where the rootfs is embedded within kernel image at build time.

Embedded systems generally use a bootloader which we will avoid here for the sake of simplicity (although u-boot is well supported for both ARC cores).

As the title suggests this document covers manual build using more of prebuilt components. There's a richer build environment based on **Buildroot** project which you can use to build a customized ARC Linux system from scratch. Refer to [https://github.com/foss-for-synopsys-dwc-arc-processors/linux/wiki/How-to-build-filesystem-and-kernel-images-for-ARC-cores-with-Buildroot](https://github.com/foss-for-synopsys-dwc-arc-processors/linux/wiki/How-to-build-filesystem-and-kernel-images-for-ARC-cores-with-Buildroot)

# (B) Prerequisites
 (1). This document assumes a **Linux host** (it could be a native Linux server or even a Virtual Machine such as VirtualBox/VMware Player running a Linux installation)

 (2). We will use a **prebuilt Busybox based rootfs** which can be downloaded from this organization's github portal.  HS38 and ARC700 require different rootfs's as they are based on different Instructions Set Architecture (ISA) versions: ARCv2 and ARCompact respectively.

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
 (3). **ARC GNU toolchain**:
As of this writing (May 2015) building Linux for HS38 vs. ARC700 core requires a differently configured/built GNU toolchain [footnote]. Since the gcc driver is named the same for both (arc-linux-uclibc-gcc), please ensure you use the right variant of toolchain.

  * Prebuilt toolchains can be downloaded from [https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases/tag/arc-2014.12)
  * For building your own toolchain refer to [https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-2014.12/README.md](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-2014.12/README.md)
  * For Synopsys internal users, Farm Machines in US01 host these tools as modules
```bash
$ csh
$ module avail arc_gnu
--------------- /global/etc/modulefiles/freeware/opensource -------------------------
arc_gnu/2014.12-elf32(default) arc_gnu/2014.12-linux-arc700   arc_gnu/2014.12-linux-archs
```
 (4). Prepend GNU toolchain's bin folder to **PATH**
`$ export PATH=/abs-path-to-gnu-tools/bin:$PATH`

# (C) Building ARC Linux kernel

 (1). Downloading/building kernel might require some **additional host packages** (git, make, ncurses-devel...) to be installed on Host machine. This might vary for your host distro (RedHat or Debian etc)

 (2). **Downloading ARC Linux** kernel sources
ARC Linux is supported in upstream kernel repository maintained by Linus Torvalds (https://www.kernel.org/). As of August 2015 (v4.2 release), supports both ARC700 as well as ARC HS38x cores.

  * Using git to fetch the kernel repository
```bash
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
$ cd linux
$ # optionally get a specific upstream tag: git checkout -b arc-4.2 v4.2
```
  * Alternately, a quicker way is to download the source tarball (which lacks any revision history)
```bash
$ wget https://kernel.org/pub/linux/kernel/v4.x/linux-4.2.2.tar.xz
$ tar -Jxf linux-4.2.2.tar.xz ; mv linux-4.2.2 linux
```
Note that the initramfs extracted in step (B)2 and kernel source need to be at same directory hierarchy.

 (3). **Configure Linux kernel** for one of the many supported ARC platforms / target systems.
  *  nSIM OSCI Linux Virtual Platform (simulation based) for ARC 770D as well as HS38
  *  ARC Software Development Platforms (SDP): AXS101 (ARC770D based), AXS103 (HS38x based)

  For each supported platform, ARC Linux contains a "defconfig" which configures the kernel appropriately: preselects the right ISA, Processor, Device Tree, relevant device drivers etc.<br>
       AXS103 SDP        : `$ make ARCH=arc axs103_smp_defconfig`<br>
       AXS101 SDP        : `$ make ARCH=arc axs101_defconfig`<br>
       OSCI VP for HS38  : `$ make ARCH=arc nsimosci_hs_defconfig`<br>
       OSCI VP for HS38x2: `$ make ARCH=arc nsimosci_hs_smp_defconfig`<br>
       OSCI VP for ARC770: `$ make ARCH=arc nsimosci_defconfig`<br>
       ZeBu for HS38     : `$ make ARCH=arc zebu_hs_defconfig`<br>
       ZeBu for HS38x2   : `$ make ARCH=arc zebu_hs_smp_defconfig`<br>

(4). **Build** the kernel image

```bash
$ make ARCH=arc -j
```
The kernel binary vmlinux is generated

# (D) Troubleshooting

 1. On SNPS Farm Machines, default versions of make or git might not work<br>
/depot/git-1.8.4.3/bin/git<br>
/depot/make-3.82.bin/make

 2. Trouble accessing github