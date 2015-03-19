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

# Requirements

Linux kernel build system is meant to be run on Linux host and because of that fact to proceed with instructions below it is necessary to have access to Linux-powered host computer (be it laptop, desktop or remote server) or virtual machine (for example VirtulBox or VMWare player).

Most probably Linux host user has access to doesn't have all required software packages installed. This means that there will be a need to install new software packages on the machine which in its turn requires rood/administrator privileges. That's why for starters it might be useful and definitely it's very safe to setup virtual machine (it's possible even if user already uses Linux host).

Two most popular virtual machines available free of charge are VirtualBox from Oracle ([Installing VirtualBox and extension packs](https://www.virtualbox.org/manual/ch01.html#intro-installing)) and VMWare Player ([VMware Player Documentation](https://www.vmware.com/support/pubs/player_pubs.html)).

Once virtual machine is installed Linux distribution of choice has to be installed as a guest OS in virtual machine. Please follow instructions provided for your virtual machine.

We recommend to use either Ubuntu LTS (as of writing this is 14.04) or CentOS 6 or 7.
These distributions have pretty long life cycle (Ubuntu 14.04 will be supported by Canonical until April 2019, CentOS 6 will reach end of life in November 2020 and CentOS 7 in June 2024) so they will be around for quite some time and user may expect instructions below to work through all this time.

#Buildroot

Buildroot is an open source project (essentially set of smart Makefiles) that automates the process of (optionally) building a tool-chain, downloading and cross-compiling various packages (including the kernel) and combining those into a binary image which can be run on target.

## Prerequisites

Please refer to Buildroot documentation and in particular section [System requirements](http://buildroot.uclibc.org/downloads/manual/manual.html#requirement) that lists mandatory and optional packages needed for successful completion of Buildroot execution.

Depending on Linux distribution installed on development host procedure of package installation will differ.
On RedHat-based distros (RedHat, CentOS, Fedora etc) user needs to run:
```bash
yum install -y subversion binutils bzip2 gcc gcc-c++ gawk gettext flex ncurses-devel zlib-devel make patch unzip perl-ExtUtils-MakeMaker glibc glibc-devel glibc-static quilt ncurses-lib sed sdcc intltool sharutils bison wget
```

On Debian-based distros (Debian, Ubuntu, Mint etc) user needs to run:
```bash
sudo apt-get install build-essential subversion libncurses5-dev zlib1g-dev gawk gcc-multilib flex git-core gettext libssl-dev
```

## Getting Buildroot

Download latest official Buildroot release tarball from [http://buildroot.uclibc.org/download.html](http://buildroot.uclibc.org/download.html) (as of this writing it is version 2015.02).
```bash
$ wget http://buildroot.uclibc.org/downloads/buildroot-2015.02.tar.gz
$ tar -xf buildroot-2015.02.tar.gz
```

## Configuring Buildroot

Now it is required to configure Buildroot so it generates executables for desired hardware, select origin of Linux kernel sources, its version and defconfig name, software packages to be built as well.

Below is a step-by-step Buildroot configuration guide with screen-shots:
```bash
$ cd buildroot-2015.02
$ make menuconfig
```

### Select target architecture

Go to Target options -> Target Architecture

[[images/buildroot/01.png]]
[[images/buildroot/02.png]]

### Select target architecture

Little-endian or big-endian ARC

[[images/buildroot/03.png]]
[[images/buildroot/04.png]]

### Select preferred version of ARC core

As of this writing following ARC cores are supported:
 * ARC 750D
 * ARC 770D
 * ARC HS38

[[images/buildroot/05.png]]

### Modify toolchain configuration
To do it first return to the main menu with exit "button" until you're at the top-level menu and navigate to "Toolchain" sub-menu.

[[images/buildroot/06.png]]

There're lots of options to enable. You only need to select either one if you do need it.

For example if you need C++ compiler then select *Enable C++ support*.
Some packages that you can build with Buildroot may require support of particular features of toolchain so if that requirement is not met you'll need to go back to toolchain configuration to enable a missing feature.

As soon as this step is complete it's possible to build toolchain only. Just exit configuration utility saving your new configuration and issue `make toolchain` command in console.

### Select software packages to be built

Buildroot has more than 1200 packages available that user may build with 1 mouse click.
Go to "Target packages" and select packages you need.

[[images/buildroot/11.png]]

### Configure Linux kernel to be built

If there's a need to build not only toolchain and software packages but Linux kernel as well it is possible to do automatically with Buildroot.

Go to "Kernel" sub-menu, enable kernel building...

[[images/buildroot/07.png]]

Select version, and output format.

If you're going to use JTAG to load built kernel image onto the target then select ***vmlinux***. If you're going to load kernel via U-Boot then select ***uImage***.

[[images/buildroot/08.png]]

### Filesystem images

Depending on your use-case you may need different type of filesystem image.

[[images/buildroot/09.png]]

The most common use-cases are:

 1. Initial RAM filesystem built linked into Linux kernel.<br>
This builds filesystem in the same binary together with kernel itself and so user will need to load only one file on target and execute it. No additional storage is required in this case.

 2. jffs2 root filesystem<br>
This is used for putting root filesystem on embedded flash media on the target

 3. tar the root filesystem<br>
This will generate a tarball with full copy of root filesystem. Contents could be extracted for example on removable device (Sd/MMC-card, USB-flash drive or external HDD) and then attached to the target.

### Building everything

Once user is done with configuration it's time to execute a build process.
This is done as simple as issing `make` command in terminal.

After build process is finished, results could be found in ```output/images/```.

Note that buildroot also downloads tarballs with sources and this may take significantly longer compared to building itself especially if your internet connection is slow.

To address mentioned problem user may use so-called offline build. First user downloads all sources with `make source` command and then building itself could be done without connection to internet at all.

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