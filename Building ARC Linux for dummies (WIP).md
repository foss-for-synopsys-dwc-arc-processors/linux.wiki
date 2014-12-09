A minimal Designware ARC Linux system requires the following:

* ARC Linux kernel (OS itself) built for a specific ISA (ARCompact/ARCv2) and corresponding supported platform (SDP Boards, nSIM based virtual platform...)
* A rootfs (root file system) containing system libraries (libc, libm ...), system programs (init, shell ...) and utilities (mount, ls ...) which are executed after bootup
* Host GNU tool-chain to generate one/both of the above from the corresponding sources: essentially to cross-compile anything to run for ARC on typical x86 host

ARC Linux is typically built with initramfs i.e. the rootfs embedded within kernel image at build time given the typical minimal boot environment.
* lack of external storage peripherals (which would otherwise host the rootfs file system)
* lack of boot loader (which would otherwise notify kernel of the root fs continer/path)

There are two ways to build a Linux system for ARC Cores with GNU tools:
    using Buildroot
    manually

Buildroot is click-n-go system and recommended for new Linux users to  quickly try out ARC Linux, skipping lot of details under the hood. Manual build is opted by advanced users who need specific versions or build configurations of tool chain, uClibc, kernel.

Buildroot

Buildroot is an open source project (essentially set of smart Makefiles) that automates the process of (optionally) building a tool-chain, downloading and cross-compiling various packages (including the kernel) and combining those into a binary image which can be run.

To use buildroot, the ARC Buildroot repository (upstream doesn't support HS38 Processors yet) needs to be fetched first

$ git clone git//github.com:foss-for-synopsys-dwc-arc-processors/buildroot.git
$ cd buildroot
$ make axs103_defconfig  # Configures system for ARC HS processor (ARC AXS103 SDP FPGA board)
            OR
$ make axs101_defconfig  # Configures system for ARC700 processor (ARC AXS101 SDP board)
$ make

After a few hours, kernel with built-in initramfs is generated at output/images/vmlinux

Manual Build

In this method one/more of ARC Linux system components are built or available prebuilt versions are used.

1. Availability of ARC GNU tool-chain
1a. Prebuilt toolchain (for xxx) can be downloaded from
1b. For building your own tool-chain refer to < URL of README.md >

Assuming tool-chain is installed at INSTALL_ROOT, add it's bin folder to PATH
$ export PATH=/abs-path-to-gnu-tools/bin:$PATH

2. Availability of minimal root file system (for use as initramfs)

Download the prebuilt rootfs from github

# For Linux for ARC HS38:
$ wget https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz
$ tar xzf arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz

# For Linux for ARC 770D:
$ wget https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/ARC700/arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz
$ tar xzf arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz

(kernel .config file contains CONFIG_INITRAMFS_SOURCE

3. 

You can run Linux kernel for DesignWare ARC Cores on following target systems:

    nSIM OSCI Linux Virtual Platform (uses software simulation of target hardware) can run Linux for both ARC 770D and HS38
    DesignWare ARC Software Development Platforms:
        AXS101 can run Linux for ARC 770D
        AXS103 can run Linux for ARC HS38



Building Kernel

Change directory to the Linux directory:

$ cd $SRC_ROOT/linux

Configure Linux for desired target platform.

    For AXS103 Software Development Platform:

    $ make ARCH=arc axs103_defconfig

    For AXS101 Software Development Platform:

    $ make ARCH=arc axs101_defconfig

    For Linux Virtual Platform for HS38:

    $ make ARCH=arc nsimosci_hs_defconfig

    For Linux Virtual Platform for HS38x2:

    $ make ARCH=arc nsimosci_hs_smp_defconfig

    For Linux Virtual Platform for ARC770D:

    $ make ARCH=arc nsimosci_defconfig

Now build Linux image:

$ make ARCH=arc

