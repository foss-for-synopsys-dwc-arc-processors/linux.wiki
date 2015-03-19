This article provides basic information on how to get AXS103 board with working Linux distribution on top of it.

# Preparation of the hardware (SDP mother-board and AXC003 FPGA-tile).

Please refer to AXC003_UserGuide.pdf for getting information on proper settings of DIP-switches and jumpers.

# Creation of software image that includes Linux kernel and filesystem

Before you start please take a look at this article that covers Buildroot usage in more details: [How to build filesystem and kernel images for ARC cores with Buildroo](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/wiki/How-to-build-filesystem-and-kernel-images-for-ARC-cores-with-Buildroot)

```bash
$ wget http://buildroot.uclibc.org/downloads/buildroot-2015.02.tar.gz
$ tar -xf buildroot-2015.02.tar.gz
$ cd buildroot-2015.02
```

Download and apply patch that adds defconfigs for AXS10x boards and necessary files:
```bash
$ wget https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot/commit/0d2f0c4035058caf0c8e766238c93c58b0c47088.patch
$ patch -p1 < 0d2f0c4035058caf0c8e766238c93c58b0c47088.patch
```

Now configure Buildroot from default configuration for AXS103 and execute building procedure:
```bash
$ make snps_axs103_defconfig
$ make
```

# Execution of Linux image on the target board

Once Buildroot successfully creates output images it's time to load Linux image onto the target and run it.

## Preparation of the target board

### Console
 1. Connect LCD display to HDMI port of the board
 2. Connect USB-keyboard to the USB-port of the board
 3. Connect USB-cable from your host PC to the DataPort (used for serial communication and for built-in Digilent JTAG)

Debug consoles will be instantiated on both so-called "data-port" and on HDMI/USB.
It means that user may interact with running Linux distribution by means of either serial console or pair LCD (that displays console) and keyboard (that sends keypresses to the console).

To use serial console user must setup serial-port terminal on his host PC/laptop. In case of Windows it might be HyperTerminal or Putty, in case of Linux host it might be minicom, gtkterm or cutecom. Terminal client must be set to baud-rate 115200, 8 bits.

### Execution

Make sure JTAG-probe is attached to the board.

It's possible to use either Ashling Opella-XD JTAG probe or Digilent HS1/HS2 probe.

In case of Ashling Opella-XD following command-line should be used:
```bash
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 output/images/vmlinux
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 output/images/vmlinux
mdb -multifiles=core0,core1 -run -cl
```

In case of Digilent HS1/HS2 following command-line should be used:
```bash
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 output/images/vmlinux
mdb -pset=2 -psetname=core1 -digilent -prop=download=2 output/images/vmlinux
mdb -multifiles=core0,core1 -run -cl
```

At this point you'll see a greeting in console like this:
```bash
```