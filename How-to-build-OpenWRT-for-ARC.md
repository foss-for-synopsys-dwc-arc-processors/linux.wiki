# Introduction

OpenWRT is an embedded Linux distribution that is typically meant to be used on wireless routers.
This article will show how to build OpenWRT to be run on ARC SDP development board.

Note even though ARC SDP has no built-in wireless interfaces it's possible to attach external USB Wi-Fi dongle and  then use ARC SDP as wireless access point.

Unfortunately not all USB Wi-Fi dongles may work in access point mode (most are supposed to be used only as wireless clients) and not all wireless chipsets are supported in recent versions of Linux kernel it makes sense to use USB Wi-Fi dongles based on Atheros so-called ath9k_htc chips: AR7010 (list of known devices with that chipset - https://wikidevi.com/wiki/Atheros_AR7010) or AR9271 (list of known devices with that chipset - https://wikidevi.com/wiki/Atheros_AR9271).

One of widely available dongles is TP-Link TL-WN722N (https://wikidevi.com/wiki/TP-LINK_TL-WN722N) and we use it as a reference device for OpenWRT on ARC SDP.

Additionally it's possible to build and run OpenWRT in nSIM simulator environment. This is useful for debugging purposes and simple smoke-testing if image will boot at all in user-space or not.

So in this guide we'll touch both kinds of images: for real ARC SDP board as well as nSIM simulator engine.

# Prerequisites

## Software

OpenWRT could only be built on Linux host, so either real Linux host or virtual machine with Linux installed in the client should be used.

Before building OpenWRT it's important to make sure build machine has all required packages installed.
Please refer to OpenWRT Wiki where examples for different host Linux distributions are provided: https://wiki.openwrt.org/doc/howto/buildroot.exigence#examples_of_package_installations

For example for Fedora 22 it will be:
```bash
dnf install -y subversion binutils bzip2 gcc gcc-c++ gawk gettext git-core \
flex ncurses-devel zlib-devel zlib-static make patch unzip \
perl-ExtUtils-MakeMaker glibc glibc-devel glibc-static quilt sed sdcc \
intltool sharutils bison wget openssl-devel
```

## Hardware
 * Right after fresh start OpenWRT on ARC SDP will have wireless disabled and wired interface won't accept connections from outside. Because of that it is required to have ARC SDP board is connected to development host via "data-port". Serial port terminal should be available on that machine. Anything like Hyperterinal, minicom, cutecom, putty will work. Terminal must be set for baud-rate 115200 with 8 data bits, no parity, and 1 stop bit.

 * It is essential that for operating as a router ARC SDP must be connected to existing Ethernet network. Moreover it is supposed that on start the SDP board will gets its wired network settings from DHCP server, so it must present and serve wired clients.

# Building

There's been no OpenWRT release since introduction of ARC architecture in it and so one building OpenWRT for ARC will need to use either random snapshot of sources or just git clone OpenWRT repo and build right in it (which I recommend to do because it will be easier to switch to newer sources as they appear).

Here we'll discuss approach with local git repo.

* Clone OpenWRT git repository ```git clone https://git.openwrt.org/openwrt.git```
* Go into folder with local repository: ```cd openwrt```
* As of today there're 3 patches that were not yet applied to upstream master tree, these are:
 * http://patchwork.ozlabs.org/patch/604854/
 * http://patchwork.ozlabs.org/patch/604855/
 * http://patchwork.ozlabs.org/patch/608143/

  It is required to apply these patches to a local source tree which could be done with following commands:
  ```
  curl http://patchwork.ozlabs.org/patch/604854/mbox/ | git am
  curl http://patchwork.ozlabs.org/patch/604855/mbox/ | git am
  curl http://patchwork.ozlabs.org/patch/608143/mbox/ | git am
  ```
* Run configuration utility: ```make menuconfig```
* Select "Synopsys DesignWare ARC 770D" or "Synopsys DesignWare ARC HS38" as a target system, save configuration and exit from configuration utility.
 * By default OpenWRT has no WebUI, so the only way to communicate with the board will be a serial console. But it is possible to enable and build fancy LUA-based WebUI (so-called LuCI) for OpenWRT. For this we need to enable LuCI packages like this:

   ```
   scripts/feeds update
   scripts/feeds install luci
   ```
 And then select LuCI in configuration. Run ```make menuconfig``` and enable **luci** in "LuCI -> Collections".
* Run build procedure: ```make```

When building gets finished resulting images will be located in "bin" folder.

If target system was "Synopsys DesignWare ARC 770D" then following files will be produced:
 * **arc770-uClibc/openwrt-arc770-generic-axs101-initramfs.elf** – this ELF file is for use with AXS101 board
 * **arc770-uClibc/openwrt-arc770-generic-nsim_700-initramfs.elf** – this ELF file is for use with nSIM for ARC 700

If target system was "Synopsys DesignWare ARC 770D" then following files will be produced:
 * **archs38-uClibc/openwrt-archs38-generic-axs103_idu-initramfs.elf** – this ELF file is for use with AXS103 board
 * **archs38-uClibc/openwrt-archs38-generic-nsim_hs-initramfs.elf** – this ELF file is for use with nSIM for ARC HS

# Running

### Running on ARC SDP boards

Currently OpenWRT images built for ARC SDP are meant to be downloaded and executed on board with JTAG.
Make sure USB cable is connected to AXS's "dataport" - this will be used for connection to both built-in JTAG and serial console.

For example in case of AXS101 board and built-in Digilent JTAG probe this is as easy as:
```bash
mdb -digilent bin/arc770-uClibc/openwrt-arc770-generic-axs101-initramfs.elf
```

For more options please refer to an article which talks on how to [run and debug Linux kernel with MetaWare Debugger](How-to-debug-Linux-kernel-with-MetaWare-Debugger).

If recommended USB Wi-Fi dongle is attached to the AXS101 board then after boot it is required to enable wireless interface (it is disabled by default). This could be done from serial console (which is available via AXS's "dataport") this way:
```bash
uci set wireless.radio0.disabled=0
/etc/init.d/network restart
```

At this point new (open, i.e. with no encryption) Wi-Fi network "OpenWrt" will appear and users will be able to connect to it.

If LuCI WebUI was enabled before building OpenWRT then from devices connected to OpenWRT Wi-Fi network one may navigate to http://192.168.1.1 and play with OpenWRT administration interface. Note by default user name is "root" and password is not set (i.e. leave "password" field empty).

### Running in nSIM

For that user needs to have nSIM simulator (even Free) installed on development machine.
And then following command-line will work:
```
nsimdrv -prop=nsim_isa_family=a700 -prop=nsim_isa_atomic_option=1 -prop=nsim_mmu=3 \
-prop=icache=32768,32,2,0 -prop=dcache=32768,32,4,0 -prop=nsim_isa_dpfp=none \
-prop=nsim_isa_shift_option=2 -prop=nsim_isa_swap_option=1 \
-prop=nsim_isa_bitscan_option=1 -prop=nsim_isa_sat=1 -prop=nsim_isa_mpy32=1 \
-prop=nsim_isa_enable_timer_0=1 -prop=nsim_isa_enable_timer_1=1 \
-prop=nsim_mem-dev=uart0 bin/arc770-uClibc/openwrt-arc770-generic-nsim_700-initramfs.elf
```

Note compared to "How to debug Linux kernel with MetaWare Debugger" article here cache line length is set to 32 bytes. This value matches cache line length of AXS101 board and so base kernel binary (without built-in deviec tree blob) is built only once both both AXS101 and nSIM.

# Useful links
1. [Development FAQ (OpenWRT Wiki)](https://wiki.openwrt.org/doc/faq/development)
2. [OpenWrt build system – Installation (OpenWRT Wiki)](https://wiki.openwrt.org/doc/howto/buildroot.exigence)
3. [Compiling OpenWrt from source (ljdelight.com)](http://ljdelight.com/compiling-openwrt-from-source/)
4. [How to debug Linux kernel with MetaWare Debugger](How-to-debug-Linux-kernel-with-MetaWare-Debugger)

# Known issues

* Unaligned access in br_multicast_add_group() (STAR 9000974739)
 * As a work-around one may try to disable "multicast to unicast" option this way:
   
   ```
   uci set network.lan.multicast_to_unicast=0
   /etc/init.d/network restart
   ```
* TL-WN722N USB Wi-Fi adapter silently dies on heavy load (STAR 9000979181)
 * There's no good work-around for this issue as of now. So if one would try to get a lot of traffic through wireless interface if will eventually fail. For example this easily happens when running Speedtest app on a smartphone. Still normal browsing works quite reliably.

    Anyways if wireless network OpenWRT silently disappears disconnect and connect back USB Wi-Fi adapter and issue ```/etc/init.d/network restart``` command in serial terminal. This will recover OpenWRT wireless network.

* By default WebUI is not available for connections via wired network (eth0).
 * This is not an issue by its nature but just a feature. Because ARC SDP is set a normal Wi-fi router it treats its wired connection as external network (WAN), keeping all wireless clients behind NAT. If it is required to access OpenWRT's WebUI via wired connection it is necessary to allow the router to accept connections from WAN like this:

   ```
   uci set firewall.@zone[1].input=accept
   uci commit firewall
   /etc/init.d/firewall restart
   ```

     Once done navigate to SDP's IP-address. Note this address is not in 192.168.1.0/24 subnet and to learn it one may run ```ifconfig``` command in serial terminal and see "inet addr" of "eth0" interface. Or alternatively from  a device that is connected to OpenWRT Wi-Fi network in OpenWRT WebUI check "Status -> Overview" page and there see "Address" in "Network -> IPv4 WAN Status".