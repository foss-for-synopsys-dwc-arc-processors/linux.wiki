This article provides basic information on how to get linux up and running on the AXS103 development system.

# AXS103 Hardware setup

The AXS103 development system consists of an ARC SDP mainboard and a new AXC003 card with an FPGA containing the ARC HS38x2 (dual core).  

Please refer to AXC003_UserGuide.pdf document contained in your AXS103 Product Documentation for detailed information on proper settings of various DIP-switches and jumpers on the AXS103 board.

# Creation of software image including Linux kernel and filesystem

This process involves using Buildroot.  Users not already familiar with Buildroot should first read this article which covers Buildroot usage in more details: [How to build filesystem and kernel images for ARC cores with Buildroot](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/wiki/How-to-build-filesystem-and-kernel-images-for-ARC-cores-with-Buildroot)

Download Buildroot from upstream Buildroot project repository:
```bash
$ wget http://buildroot.uclibc.org/downloads/buildroot-2016.02.tar.gz
$ tar -xvf buildroot-2016.02.tar.gz
$ cd buildroot-2016.02
```

Now configure Buildroot to use default configuration for AXS103 and execute building procedure:
```bash
$ make snps_axs103_defconfig
$ make
```

Building takes about 15 minutes on modern dual-core machine.
Note that build will produce following files:

* rootfs.cpio, rootfs.tar - these 2 files contain minimalistic rootfs, for example "rootfs.cpio" could be re-used when manually building Linux kernel for ARC boards.
* u-boot.bin - this is a binary image of U-Boot bootloader, it is meant to be programmed in AXS' SPI flash and then autostart on power-on.
* uImage - this is Linux kernel prepared for loading by U-Boot bootloader. When "u-boot.bin" is programmed in AXS' SPI flash and autostarts on power-on it will attempt to find uImage on the first partition of the SD-card. But if one wants to load Linux kernel directly via JTAG then "vmlinux" should be built, for that run ```make menuconfig```, go to "Kernel -> Kernel binary format" and  select "vmlinux" (BR2_LINUX_KERNEL_VMLINUX).


# Execution of Linux image on the target board with MetaWare debugger via JTAG

After Buildroot has successfully created the image we need to load this Linux image onto the target and run it. And that's exactly the case when we want to have "vmlinux" created by Buildroot instead of "uImage", so follow instructions above and enable BR2_LINUX_KERNEL_VMLINUX.

## Preparation of the target board

### IO connections for Console
 1. Connect USB-keyboard to the USB-port of the board
 2. Connect USB-cable from your host PC to the DataPort (used for serial communication and for built-in Digilent JTAG)

Debug console will be instantiated on so-called "data-port".
As a result, we may interact with running Linux distribution by means of serial console.

To use serial console we must setup serial-port terminal on host PC/laptop. In case of Windows we may use HyperTerminal or Putty, in case of Linux host we may use minicom, gtkterm or cutecom. Terminal client must be set to baud-rate 115200, 8 bits.

### Execution

Make sure JTAG-probe is attached to the board.

We may use either Ashling Opella-XD JTAG probe or Digilent HS1/HS2 probe to connect to the AXS103.

In case of Ashling Opella-XD the following command-line should be used (for MetaWare Debugger (mdb)):
```bash
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 output/images/vmlinux
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 output/images/vmlinux
mdb -multifiles=core0,core1 -run -cl
```

In case of Digilent HS1/HS2 the following command-line should be used:
```bash
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 output/images/vmlinux
mdb -pset=2 -psetname=core1 -digilent -prop=download=2 output/images/vmlinux
mdb -multifiles=core0,core1 -run -cl
```

As an alternative to MDB for downloading elf to AXS103 it's possible to use OpenOCD and Digilent HS1/HS2 probe - more information on how to do it avaialble in this article: [AXS10x and OpenOCD](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/wiki/AXS10x-and-OpenOCD).

At this point the following log messages should appear in the console:
```
Linux version 4.4.0 (ltrimas@ltrimas-z400) (gcc version 4.8.5 (Buildroot 2016.02-dirty) ) #10 SMP PREEMPT Fri Apr 8 18:37:36 MSK 2016
Memory @ 80000000 [512M] 
Machine model: snps,axs103
earlycon: Early serial console at MMIO32 0xe0022000 (options '115200n8')
bootconsole [uart0] enabled
Freq is 75MHz
AXS: AXC003 CPU Card FPGA Date: 21-3-2016
AXS: MainBoard v3 FPGA Date: 25-6-2015

IDENTITY	: ARCVER [0x52] ARCNUM [0x0] CHIPID [ 0x0]
processor [0]	: ARC HS38 R2.1 (ARCv2 ISA) 
CPU speed	: 75.00 Mhz
Timers		: Timer0 Timer1 
ISA Extn	: atomic ll64 unalign (not used)
		: mpy[opt 9] div_rem norm barrel-shift swap minmax swape
BPU		: full match, cache:512, Predict Table:8192
MMU [v4]	: 8k PAGE, 2M Super Page(not used) , JTLB 512 (128x4), uDTLB 8, uITLB 4 
I-Cache		: 64K, 4way/set, 64B Line, VIPT aliasing
D-Cache		: 64K, 2way/set, 64B Line, PIPT
SLC		: 512K, 64B Line
IOC		:
Vector Table	: 0x80000000
Uncached Base	: 0xc0000000
FPU		: SP DP 
DEBUG		: ActionPoint smaRT RTT 
OS ABI [v3]	: no-legacy-syscalls
Extn [SMP]	: ARConnect (v2): 2 cores with IPI IDU DEBUG GRTC
CONFIG_ARC_FPU_SAVE_RESTORE needed for working apps
On node 0 totalpages: 65536
free_area_init_node: node 0, pgdat 80d1fb40, node_mem_map 9fdc0000
  Normal zone: 288 pages used for memmap
  Normal zone: 0 pages reserved
  Normal zone: 65536 pages, LIFO batch:15
PERCPU: Embedded 6 pages/cpu @9fd62000 s13184 r8192 d27776 u49152
pcpu-alloc: s13184 r8192 d27776 u49152 alloc=6*8192
pcpu-alloc: [0] 0 [0] 1 [0] 2 [0] 3 
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 65248
Kernel command line: earlycon=uart8250,mmio32,0xe0022000,115200n8 console=tty0 console=ttyS3,115200n8 debug print-fatal-signals=1 consoleblank=0 video=1280x720@60
PID hash table entries: 2048 (order: 0, 8192 bytes)
Dentry cache hash table entries: 65536 (order: 5, 262144 bytes)
Inode-cache hash table entries: 32768 (order: 4, 131072 bytes)
Memory: 506784K/524288K available (4705K kernel code, 155K rwdata, 968K rodata, 7640K init, 272K bss, 17504K reserved, 0K cma-reserved)
Preemptible hierarchical RCU implementation.
	Build-time adjustment of leaf fanout to 32.
NR_IRQS:128
MCIP: IDU referenced from Devicetree 2 irqs
clocksource: ARConnect GRTC: mask: 0xffffffffffffffff max_cycles: 0x114c1bade8, max_idle_ns: 440795203839 ns
Console: colour dummy device 80x25
console [tty0] enabled
Calibrating delay loop... 73.72 BogoMIPS (lpj=368640)
pid_max: default: 32768 minimum: 301
Mount-cache hash table entries: 2048 (order: 0, 8192 bytes)
Mountpoint-cache hash table entries: 2048 (order: 0, 8192 bytes)
Idle Task [1] 9f046400
Trying to bring up CPU1 ...

IDENTITY	: ARCVER [0x52] ARCNUM [0x1] CHIPID [ 0x0]
processor [1]	: ARC HS38 R2.1 (ARCv2 ISA) 
CPU speed	: 75.00 Mhz
Timers		: Timer0 Timer1 
ISA Extn	: atomic ll64 unalign (not used)
		: mpy[opt 9] div_rem norm barrel-shift swap minmax swape
BPU		: full match, cache:512, Predict Table:8192
MMU [v4]	: 8k PAGE, 2M Super Page(not used) , JTLB 512 (128x4), uDTLB 8, uITLB 4 
I-Cache		: 64K, 4way/set, 64B Line, VIPT aliasing
D-Cache		: 64K, 2way/set, 64B Line, PIPT
SLC		: 512K, 64B Line
IOC		:
Vector Table	: 0x80000000
Uncached Base	: 0xc0000000
FPU		: SP DP 
DEBUG		: ActionPoint smaRT RTT 
OS ABI [v3]	: no-legacy-syscalls
Extn [SMP]	: ARConnect (v2): 2 cores with IPI IDU DEBUG GRTC
CONFIG_ARC_FPU_SAVE_RESTORE needed for working apps
## CPU1 LIVE ##: Executing Code...
Idle Task [2] 9f046000
Trying to bring up CPU2 ...
Timeout: CPU2 FAILED to comeup !!!
Idle Task [3] 9f05fc00
Trying to bring up CPU3 ...
Timeout: CPU3 FAILED to comeup !!!
Brought up 2 CPUs
devtmpfs: initialized
clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
NET: Registered protocol family 16
irq: no irq domain found for /cpu_card/dw-apb-gpio@0x2000/gpio-controller@0 !
SCSI subsystem initialized
usbcore: registered new interface driver usbfs
usbcore: registered new interface driver hub
usbcore: registered new device driver usb
i2c_designware e001e000.i2c: Unknown Synopsys component type: 0x00000030
pps_core: LinuxPPS API ver. 1 registered
pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
PTP clock support registered
clocksource: Switched to clocksource ARConnect GRTC
NET: Registered protocol family 2
TCP established hash table entries: 4096 (order: 1, 16384 bytes)
TCP bind hash table entries: 4096 (order: 2, 32768 bytes)
TCP: Hash tables configured (established 4096 bind 4096)
UDP hash table entries: 256 (order: 0, 8192 bytes)
UDP-Lite hash table entries: 256 (order: 0, 8192 bytes)
NET: Registered protocol family 1
RPC: Registered named UNIX socket transport module.
RPC: Registered udp transport module.
RPC: Registered tcp transport module.
RPC: Registered tcp NFSv4.1 backchannel transport module.
ARC perf	: 8 counters (48 bits), 113 conditions, [overflow IRQ support]
futex hash table entries: 1024 (order: 3, 65536 bytes)
ntfs: driver 2.1.32 [Flags: R/O].
jffs2: version 2.2. (NAND) © 2001-2006 Red Hat, Inc.
Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
io scheduler noop registered
io scheduler deadline registered
io scheduler cfq registered (default)
Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
f0005000.dw-apb-uart: ttyS0 at MMIO 0xf0005000 (irq = 45, base_baud = 2083312) is a 16550A
e0020000.uart: ttyS1 at MMIO 0xe0020000 (irq = 36, base_baud = 2083333) is a 16550A
e0021000.uart: ttyS2 at MMIO 0xe0021000 (irq = 37, base_baud = 2083333) is a 16550A
console [ttyS3] disabled
e0022000.uart: ttyS3 at MMIO 0xe0022000 (irq = 38, base_baud = 2083333) is a 16550A
console [ttyS3] enabled
console [ttyS3] enabled
bootconsole [uart0] disabled
bootconsole [uart0] disabled
[drm] Initialized drm 1.1.0 20060810
arcpgu e0017000.pgu: arc_pgu ID: 0xabbabaab
Console: switching to colour frame buffer device 160x45
arcpgu e0017000.pgu: fb0:  frame buffer device
stmmaceth e0018000.ethernet: no reset control found
stmmac - user ID: 0x10, Synopsys ID: 0x37
 Ring mode enabled
 DMA HW capability register supported
 Normal descriptors
 RX Checksum Offload Engine supported (type 2)
 TX Checksum insertion supported
 Enable RX Mitigation via HW Watchdog Timer
libphy: stmmac: probed
eth0: PHY ID 20005c7a at 1 IRQ POLL (stmmac-0:01) active
ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
ehci-platform: EHCI generic platform driver
ehci-platform e0040000.ehci: EHCI Host Controller
ehci-platform e0040000.ehci: new USB bus registered, assigned bus number 1
ehci-platform e0040000.ehci: irq 34, io mem 0xe0040000
ehci-platform e0040000.ehci: USB 2.0 started, EHCI 1.00
hub 1-0:1.0: USB hub found
hub 1-0:1.0: 1 port detected
ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
ohci-platform: OHCI generic platform driver
ohci-platform e0060000.ohci: Generic Platform OHCI controller
ohci-platform e0060000.ohci: new USB bus registered, assigned bus number 2
ohci-platform e0060000.ohci: irq 34, io mem 0xe0060000
hub 2-0:1.0: USB hub found
hub 2-0:1.0: 1 port detected
usbcore: registered new interface driver usb-storage
mousedev: PS/2 mouse device common for all mice
usbcore: registered new interface driver synaptics_usb
i2c /dev entries driver
sdhci: Secure Digital Host Controller Interface driver
sdhci: Copyright(c) Pierre Ossman
Synopsys Designware Multimedia Card Interface Driver
dw_mmc e0015000.mmc: IDMAC supports 32-bit address mode.
dw_mmc e0015000.mmc: Using internal DMA controller.
dw_mmc e0015000.mmc: Version ID is 270a
dw_mmc e0015000.mmc: DW MMC controller at irq 35,32 bit host data width,16 deep fifo
dw_mmc e0015000.mmc: No vmmc regulator found
dw_mmc e0015000.mmc: No vqmmc regulator found
dw_mmc e0015000.mmc: 1 slots initialized
sdhci-pltfm: SDHCI platform and OF driver helper
usbcore: registered new interface driver usbhid
usbhid: USB HID core driver
NET: Registered protocol family 17
NET: Registered protocol family 15
ttyS3 - failed to request DMA
Freeing unused kernel memory: 7640K (80002000 - 80778000)
Starting logging: OK
Initializing random number generator... random: dd urandom read with 31 bits of entropy available
done.
Starting network...
eth0: device MAC address fa:3d:7c:78:02:44
udhcpc (v1.24.1) started
Sending discover...
stmmaceth e0018000.ethernet eth0: Link is Up - 100Mbps/Full - flow control rx/tx
Sending discover...
Sending discover...
Sending select for 10.42.0.161...
Lease of 10.42.0.161 obtained, lease time 3600
deleting routers
adding dns 10.42.0.1
Starting dropbear sshd: OK

Welcome to the ARC Software Development Platform
axs103 login: root
# 
```

Enter login `root` and press Enter.

Note if you see following in bootlog:
```
udhcpc (v1.23.2) started
Sending discover...
Sending discover...
Sending discover...
No lease, failing
```

And also later:
```
stmmaceth e0018000.ethernet eth0: Link is Up - 100Mbps/Full - flow control rx/tx
```

That means Ethernet PHY became alive a bit too late. And that means it's required to execute DHCP discovery once again from console:
```
udhcpc
```

Now you may run whatever programs were built from your Buildroot selections.  For the default only busybox is built and installed.

```bash 
# ls /dev
bus                 tty10               tty33               tty56
console             tty11               tty34               tty57
cpu_dma_latency     tty12               tty35               tty58
full                tty13               tty36               tty59
i2c-0               tty14               tty37               tty6
i2c-1               tty15               tty38               tty60
input               tty16               tty39               tty61
kmsg                tty17               tty4                tty62
log                 tty18               tty40               tty63
mem                 tty19               tty41               tty7
memory_bandwidth    tty2                tty42               tty8
mmcblk0             tty20               tty43               tty9
mmcblk0p1           tty21               tty44               ttyS0
mmcblk0p2           tty22               tty45               ttyS1
network_latency     tty23               tty46               ttyS2
network_throughput  tty24               tty47               ttyS3
null                tty25               tty48               urandom
psaux               tty26               tty49               vcs
ptmx                tty27               tty5                vcs1
pts                 tty28               tty50               vcsa
random              tty29               tty51               vcsa1
shm                 tty3                tty52               zero
tty                 tty30               tty53
tty0                tty31               tty54
tty1                tty32               tty55
```

# Execution of Linux image on the target board with U-Boot

It's possible to use U-Boot bootloader for loading and starting Linux image on AXS103 board.
U-Boot itself could be whether pre-programmed in on-board SPI flash and start automatically on power-on or user may load it via JTAG similarly to how kernel image was loaded above.

## Preparing image with Linux kernel for loading with U-Boot

Linux kernel built with Buildroot as described above will not be suitable for use with U-Boot as it requires post-processing resulting ELF-file to add U-Boot specific header in the beginning of the image.

Fortunately Buildroot may handle it easily. Just start Buildroot's configuration utility with ```make menuconfig```, go to ***Kernel -> Kernel binary format*** and select ***uImage***. Save your new configuration, exit configuration utility and issue ```make``` command once again. You'll get "uImage" file in "output/images/vmlinux" folder. Now put that file in the root of FAT32-formatted SD-card or in shared folder on TFTP server.

## Building U-Boot for AXS103 board

Anyway U-Boot for AXS103 board could be built from upstream sources starting from v2015.10 (as of the writing this is the most recent release of U-Boot) that way:
```bash
wget ftp://ftp.denx.de/pub/u-boot/u-boot-2016.03.tar.bz2
tar -xf u-boot-2016.03.tar.bz2
cd u-boot-2016.03/
make axs103_defconfig
```

Now depending on use-case 2 different commands should be used.
 * for programming in on-board SPI flash: ```make u-boot.bin```
 * for loading U-Boot with debugger via JTAG: ```make mdbtrick```

## Flashing U‐Boot in ARC AXS10x Software Development Platforms (SDP)  
ARC AXS10x Software Development Platforms (SDP) have built-in SPI-flash storage which may be used to host auto-started applications such as bootloaders, etc.  
Detailed instructions are available in this article:  
[Flashing U‐Boot in ARC AXS10x Software Development Platforms (SDP)](https://github.com/foss-for-synopsys-dwc-arc-processors/linux/wiki/Flashing-U%E2%80%90Boot-in-ARC-AXS10x-Software-Development-Platforms-%28SDP%29)

## Loading U-Boot with debugger via JTAG
* Single-core (either single-core HW or the first core of multi-core HW)
```bash
### Ashling Opella-XD
mdb -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -nooptions -OK -memxfersize=0x8000 u-boot

### Digilent
mdb -digilent -prop=dig_speed=10000000 u-boot
```

* Dual-core SMP (first 2 cores of multi-core HW)
```bash
### Ashling Opella-XD
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 u-boot
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 u-boot
mdb -multifiles=core0,core1 -OK

### Digilent
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 u-boot
mdb -pset=2 -psetname=core1 -digilent -prop=download=2 u-boot
mdb -multifiles=core0,core1 -OK
```

* Quad-core SMP (first 4 cores of multi-core HW)
```bash
### Ashling Opella-XD
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 u-boot
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 u-boot
mdb -pset=3 -psetname=core2 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 u-boot
mdb -pset=4 -psetname=core3 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 u-boot
mdb -multifiles=core0,core1,core2,core3 -OK

### Digilent
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 u-boot
mdb -pset=2 -psetname=core1 -digilent -prop=download=2 u-boot
mdb -pset=3 -psetname=core2 -digilent -prop=download=2 u-boot
mdb -pset=4 -psetname=core3 -digilent -prop=download=2 u-boot
mdb -multifiles=core0,core1,core2,core3 -OK   
```
## Preparing U-Boot for automatic load of Linux kernel

Once U-Boot is loaded on the AXS103 board it could be used for loading Linux kernel image from different media manually and automatically.

On execution of U-Boot you'll see this in serial console:
```
U-Boot 2016.03 (Apr 12 2016 - 16:59:04 +0300)

I2C:   ready
DRAM:  512 MiB
NAND:  512 MiB
MMC:   Synopsys Mobile storage: 0
In:    serial0@e0022000
Out:   serial0@e0022000
Err:   serial0@e0022000
Net:   
Warning: ethernet@e0018000 (eth0) using random MAC address - de:b2:a1:6e:99:4c
eth0: ethernet@e0018000
Hit any key to stop autoboot:  0
AXS#
```

Press any key to stop count-down and make sure U-Boot doesn't go to execute automatic boot sequence.

U-Boot is controlled with its specific set of commands. List of available commands could be obtained with ```?``` or ```help``` command like that:
```bash
AXS# ?
?       - alias for 'help'
base    - print or set address offset
bdinfo  - print Board Info structure
boot    - boot default, i.e., run 'bootcmd'
bootd   - boot default, i.e., run 'bootcmd'
bootelf - Boot from an ELF image in memory
bootm   - boot application image from memory
bootp   - boot image via network using BOOTP/TFTP protocol
bootvx  - Boot vxWorks from an ELF image
cmp     - memory compare
coninfo - print console devices and information
cp      - memory copy
crc32   - checksum calculation
dhcp    - boot image via network using DHCP/TFTP protocol
echo    - echo args to console
editenv - edit environment variable
eeprom  - EEPROM sub-system
env     - environment handling commands
fatinfo - print information about filesystem
fatload - load binary file from a dos filesystem
fatls   - list files in a directory (default /)
fatsize - determine a file's size
fdt     - flattened device tree utility commands
go      - start application at address 'addr'
help    - print command description/usage
i2c     - I2C sub-system
iminfo  - print header information for application image
imxtract- extract a part of a multi-image
itest   - return true/false on integer compare
loadb   - load binary file over serial line (kermit mode)
loads   - load S-Record file over serial line
loadx   - load binary file over serial line (xmodem mode)
loady   - load binary file over serial line (ymodem mode)
loop    - infinite loop on address range
md      - memory display
mm      - memory modify (auto-incrementing address)
mmc     - MMC sub system
mmcinfo - display MMC info
mw      - memory write (fill)
nand    - NAND sub-system
nboot   - boot from NAND device
nfs     - boot image via network using NFS protocol
nm      - memory modify (constant address)
ping    - send ICMP ECHO_REQUEST to network host
printenv- print environment variables
rarpboot- boot image via network using RARP/TFTP protocol
reset   - Perform RESET of the CPU
run     - run commands in an environment variable
saveenv - save environment variables to persistent storage
setenv  - set environment variables
sleep   - delay execution for some time
source  - run script from memory
tftpboot- boot image via network using TFTP protocol
version - print monitor, compiler and linker version
```

It's also possible to create scripts - sequences of commands to be executed one by one. And a script with special name ```bootcmd``` is automatically executed after boot delay gets expired.

And so we may tune that script for our purposes.

 * To load Linux image from SD-card: ```setenv bootcmd fatload mmc 0\; bootm```
 * To load Linux image from TFTP server: ```setenv dhcp\; bootm```

Note that for loading image from TFTP server it's required:
 1. To assign a valid MAC-address to AXS103 board with the following command: ```setenv ethaddr 66:55:44:33:22:11```
 2. Specify IP-address of TFTP server with command: ```setenv serverip 10.11.12.13```

When all preparations are done it's good to save modifications of U-Boot environment with ```saveenv``` command.

And with ```boot``` command or with restart of U-Boot (whether with reset button if U-Boot is pre-programmed in SPI flash or with reload of U-Boot elf with MDB) you'll be able to load and start Linux kernel.
