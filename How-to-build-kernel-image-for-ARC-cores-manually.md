# Introduction
A minimal Designware ARC Linux system requires the following:

 * Linux kernel built for a specific ISA (ARCompact/ARCv2) and corresponding supported platform (SDP Boards, nSIM based virtual platform...)
 * rootfs (root file system) containing system libraries (libc, libm ...), system programs (init, shell ...) and utilities (mount, ls ...) which are executed after bootup
 * Host GNU tool-chain to generate one/both of the above from the corresponding sources: essentially to cross-compile anything to run for ARC on typical x86 host

ARC Linux is typically built with initramfs i.e. the rootfs embedded within kernel image at build time given the typical minimal boot environment. This is especially useful in following cases:
 * lack of external storage peripherals (which would otherwise host the rootfs file system)
 * lack of boot loader (which would otherwise notify kernel of the root fs continer/path)

# Requirements

Linux kernel build system is meant to be run on Linux host and because of that fact to proceed with instructions below it is necessary to have access to Linux-powered host computer (be it laptop, desktop or remote server) or virtual machine (for example VirtualBox or VMWare player).

Most probably Linux host user has access to doesn't have all required software packages installed. This means that there will be a need to install new software packages on the machine which in its turn requires rood/administrator privileges. That's why for starters it might be useful and definitely it's very safe to setup virtual machine (it's possible even if user already uses Linux host).

Two most popular virtual machines available free of charge are VirtualBox from Oracle ([Installing VirtualBox and extension packs](https://www.virtualbox.org/manual/ch01.html#intro-installing)) and VMWare Player ([VMware Player Documentation](https://www.vmware.com/support/pubs/player_pubs.html)).

Once virtual machine is installed Linux distribution of choice has to be installed as a guest OS in virtual machine. Please follow instructions provided for your virtual machine.

We recommend to use either Ubuntu LTS (as of writing this is 14.04) or CentOS 6 or 7.
These distributions have pretty long life cycle (Ubuntu 14.04 will be supported by Canonical until April 2019, CentOS 6 will reach end of life in November 2020 and CentOS 7 in June 2024) so they will be around for quite some time and user may expect instructions below to work through all this time.

# Prerequisites

To build Linux kernel on your host machine you need to have a number of software packages installed. for example C compiler (gcc), git for getting sources from remote repository etc.

Depending on Linux distribution installed on development host procedure of package installation will differ.
On RedHat-based distros (RedHat, CentOS, Fedora etc) user needs to run:
```bash
sudo yum install gcc make git ctags ncurses-devel
```

On Debian-based distros (Debian, Ubuntu, Mint etc) user needs to run:
```bash
sudo apt-get install libncurses5-dev gcc make git exuberant-ctags
```

## ARC GNU tool-chain
  1. Prebuilt toolchains can be downloaded from [https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases)
  2. For building your own tool-chain refer to [https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-2014.12/README.md](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-2014.12/README.md)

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