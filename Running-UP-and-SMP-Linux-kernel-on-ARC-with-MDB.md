## Command lines
* Single-core (either single-core HW or the first core of multi-core HW)
```bash
# Ashling Opella-XD
mdb -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -nooptions -OK -memxfersize=0x8000 vmlinux

# Digilent
mdb -digilent -prop=dig_speed=10000000 vmlinux
```

* Dual-core SMP (first 2 cores of mutil-core HW)
```bash
# Ashling Opella-XD
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 vmlinux
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -multifiles=core0,core1 -OK

# Digilent
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 vmlinux
mdb -pset=2 -psetname=core1 -digilent -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -multifiles=core0,core1 -OK
```

* Quad-core SMP (first 4 cores of mutil-core HW)
```bash
# Ashling Opella-XD
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 vmlinux
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -pset=3 -psetname=core2 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -pset=4 -psetname=core3 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -multifiles=core0,core1,core2,core3 -OK

# Digilent
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 vmlinux
mdb -pset=2 -psetname=core1 -digilent -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -pset=3 -psetname=core2 -digilent -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -pset=4 -psetname=core3 -digilent -connect_only -off=download -loadexec="eval pc=_sinittext" vmlinux
mdb -multifiles=core0,core1,core2,core3 -OK
```

## Notes

* JTAG frequency should be at least 2 times lower than ARC core frequency.
For 50MHz FPGA **-jtag_frequency=12MHz** is proven to work, while higher values may trigger problems like inconsistent memory values on elf load etc.

* **-memxfersize=0x8000** instructs debugger to send 32k blocks to Opella-XD.<br/>
This significantly increases speed of elf download to target via JTAG.

* **-prop=jtag_optimise=1** turns off checking of the JTAG status registers by Opella-XD between
successive JTAG read and write operations.<br/>
This significantly increases speed of elf download to target via JTAG.

* To escape specification of full path to **opxdarc.so** create a symlink to the .so in **MW_HOME/MetaWare/arc/bin** like this:
```bash
cd __path_to_opellaxdforarc_installation__
ln -s $PWD/opxdarc.so $MW_HOME/MetaWare/arc/bin/opxdarc.so
```