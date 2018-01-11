U-Boot bootloader already being powerful and flexible tool for loading executables from different medias and running them on the target platform was specifically extended for HSDK platform with additional functionality that allows users to better utilize configurabilty of the HSDK board. 

## Clock tree manipulations

The HSDK board internally uses a number of PLLs that clock the main components of the ARC core as well as all data buses and peripherals. The most obvious task is to display clock values currently set in the hardware. Also depending on use-case different combinations of clock values could be set to those PLLs right from U-boot. All this could be done with the following command.

### `hsdk_clock`

Manage clocks on HSDK.

The following sub-commands are available:
#### `hsdk_clock set`
Set clocks frequencies to values specified in environment variables or in command line arguments.

Set clock from `axi_freq`, `cpu_freq` and `tun_freq` environment variables (all values are in MHz):
```
hsdk_clock set
```
Set clock from `axi_freq`, `cpu_freq` and `tun_freq` command line arguments (All values are in MHz):
```
hsdk_clock set tun_freq 125 axi_freq 600 cpu_freq 400
```

#### `hsdk_clock get`
Save clock frequencies to `axi_freq`, `cpu_freq` and `tun_freq` environment variables

```
hsdk_clock get
```

#### `hsdk_clock print`
Show CPU, AXI, DDR and TUNNEL current clock frequencies.
```
hsdk_clock print
```
Normal output of `hsdk_clock print` command is something like that:
```
hsdk# hsdk_clock print
HSDK: clock 'cpu-clk' rate 500 MHz
HSDK: clock 'tun-clk' rate 50 MHz
HSDK: clock 'axi-clk' rate 400 MHz
HSDK: clock 'ddr-clk' rate 334 MHz
```

#### `hsdk_clock print_all`
Show all current used clock frequencies.

```
hsdk_clock print_all
```
Normal output of `hsdk_clock print_all` command is something like that:
```
hsdk# hsdk_clock print_all
HSDK: clock 'cpu-pll' rate 500 MHz
HSDK: clock 'cpu-clk' rate 500 MHz

HSDK: clock 'sys-pll' rate 400 MHz
HSDK: clock 'apb-clk' rate 200 MHz
HSDK: clock 'axi-clk' rate 400 MHz
HSDK: clock 'eth-clk' rate 400 MHz
HSDK: clock 'usb-clk' rate 400 MHz
HSDK: clock 'sdio-clk' rate 400 MHz
HSDK: clock 'gfx-core-clk' rate 400 MHz
HSDK: clock 'gfx-dma-clk' rate 400 MHz
HSDK: clock 'gfx-cfg-clk' rate 200 MHz
HSDK: clock 'dmac-core-clk' rate 400 MHz
HSDK: clock 'dmac-cfg-clk' rate 200 MHz
HSDK: clock 'sdio-ref-clk' rate 100 MHz
HSDK: clock 'spi-clk' rate 34 MHz
HSDK: clock 'i2c-clk' rate 200 MHz
HSDK: clock 'uart-clk' rate 34 MHz

HSDK: clock 'ddr-clk' rate 334 MHz

HSDK: clock 'tun-pll' rate 150 MHz
HSDK: clock 'tun-clk' rate 50 MHz
HSDK: clock 'rom-clk' rate 150 MHz
HSDK: clock 'pwm-clk' rate 75 MHz
```

## Booting linux from uImage
HSDK U-Boot has special implementation of `bootm` command.
HSDK `bootm` command takes into account value of `core_mask` environment variable
and launch linux only on chosen CPUs. If external linux device tree blob is proveded
to `bootm` it also patches status property of each CPU node according to value of `core_mask` environment variable.

There is an example of launching linux on three cores. Linux image (uImage) and 
linux device tree blob (hsdk.dtb) are readed from first FAT partition of SD card. `core_mask` is implicitly set to 0x7 by `hsdk_hs38x3` script command.
```
fatload mmc 0:1 0x82000000 uImage
fatload mmc 0:1 0x81000000 hsdk.dtb
run hsdk_hs38x3;
bootm 0x82000000 - 0x81000000
```

## U-Boot image update in on-board SPI-flash
It's possible to update U-Boot image that is automatically started by boot-ROM with newer image.
It could be done by proveded in defaul U-Boot environment `update_uboot` script like that:
```
run update_uboot
```
Normal output of `update_uboot` script command is something like that:
```
hsdk# run update_uboot
reading u-boot.head
355204 bytes read in 25 ms (13.5 MiB/s)
SF: Detected sst26wf016 with page size 256 Bytes, erase size 4 KiB, total 2 MiB
SF: 393216 bytes @ 0x0 Erased: OK
device 0 offset 0x0, size 0x60000
SF: 393216 bytes @ 0x0 Written: OK
u-boot update: OK
```

## Known hsdk u-boot limitations:
1. Apps should invalidate all caches at the beginning of the execution.