Welcome to the ARC Linux wiki - your source for all things related to running linux on DesignWare ARC Processors!<br>
This site provides general instructions and how-to guides for building/running/debugging ARC Linux, some kernel internals information and miscellaneous tips and tricks related to ARC Linux (among other things). 

Introduction
------------
This repository is strictly being used to maintain older kernels supporting specific Synopsys Development Systems and Prototyping Kits using ARC Processors.  

ARC Licensees and users of ARC-based ICs looking for ARC linux sources should download the desired kernel version from https://www.kernel.org.  Support for the ARC architecture is present and being maintained on https://www.kernel.org since release 3.18 for ARC700 Family of Processors and release 4.2 for ARC HS38 Family of Processors. 

Asking Questions and Reporting Issues with ARC Linux
----------------------------------------------------
 * [linux-snps-arc](http://lists.infradead.org/mailman/listinfo/linux-snps-arc) is the public mailing list for ARC Linux related discussions, questions, submitting patches
 * You could also open a [github issue](https://github.com/foss-for-synopsys-dwc-arc-processors/linux/issues)

Building ARC Linux
------------------

* [[Building Linux kernel with Filesystem Using Buildroot]]
* [[Building Linux kernel and Filesystem Separately]]
* [[Configuring Buildroot and Linux Kernel]]

Running ARC Linux on Simulators
-------------------------------

* [[Building Linux for a Simulation and Running on nSIM]]
* [[Running Linux on nSIM Using MetaWare Debugger]]
* [[Running Linux on VDK]]
* [[Running Linux on QEMU]]

Running ARC Linux on Various Supported Platforms
------------------------------------------------
 * [How to Build and Run OpenWRT for ARC](How-to-Build-and-Run-OpenWRT-for-ARC)
 * [Getting Started with Linux on ARC AXS103 Software Development Platform (SDP)](Getting-Started-with-Linux-on-ARC-AXS103-Software-Development-Platform-(SDP))
 * [How to run ARC Linux on HS38 VDK](How-to-run-ARC-Linux-on-HS38-VDK)
 * [Getting Started with Linux on ARC HSDK Platform](Getting-Started-with-Linux-on-ARC-HSDK)
 * [How to run and debug ARC Linux kernel (with MetaWare Debugger)](How-to-run-ARC-Linux-kernel-and-debug-(with-MetaWare-Debugger))

Kernel Internals
----------------
 * [ARC Linux Syscall ABI Compatibility](ARC-Linux-Syscall-ABI-Compatibility)
 * [Page tables implementation on ARC](Page-tables-implementation-on-ARC)
 * [ARC MMU features ASID and SASID](ARC-MMU-features-ASID-and-SASID)

Tips and Tricks
---------------
 * [How to get all dynamic printk messages on boot](How-to-get-all-dynamic-printk-messages-on-boot)
 * [How to enable USB mouse & keyboard in Qt applications](How-to-enable-USB-mouse-&-keyboard-in-Qt-applications)

Archive
-------

 * [How to quickly get started with Linux for ARC cores with prebuilt components](How-to-quickly-get-started-with-Linux-for-ARC-cores-with-prebuilt-components)
 * [How to build filesystem and kernel images for ARC cores with Buildroot](How-to-build-filesystem-and-kernel-images-for-ARC-cores-with-Buildroot)
