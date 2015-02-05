# Simulation
## Instruction-set simulator (olde good MDB's built-in)
####  ARC770 defaut configuration (matches "nsim_700_defconfig")
```bash
mdb -sim -a7 -mmu -Xmpy -toggle=deadbeef=1 -icache=16384,64,2,o -dcache=16384,64,4,o -simextp=SCDIR/bin/termsim,term_base=0xc0fc1000,term_port=1,term_int_vector=5,term_tcpport=+0 -memalloc=0x14000000 -on=enable_exceptions -core4 -mmuv3 -prop=icache_version=3 -prop=dcache_version=3 -prop=jtlb_ways=2 -prop=mmu_pagesize=8192 vmlinux
```
## nSIM via MDB
####  ARC770 defaut configuration (matches "nsim_700_defconfig")
```bash
mdb -nsim -av2hs -toggle=include_local_symbols=1 -profile -prop=cpunum=0 -mmuv4 -Xrtc -Xatomic -Xtimer0 -Xtimer1 -Xmpyd -Xqmpyh -Xdiv_rem -toggle=deadbeef=1 -prop=nsim_mem-dev=uart0,base=0xc0fc1000,irq=24 -prop=mmu_pagesize=8192 -prop=mmu_super_pagesize=2097152 -prop=mmu_stlb_entries=16 -prop=mmu_ntlb_ways=4 -prop=mmu_ntlb_sets=128 -icache=16384,64,2,o -dcache=16384,64,4,o -prop=nsim_isa_aps_feature=1 -prop=nsim_isa_num_actionpoints=4 -prop=nsim_isa_ll64_option=1 -run -cl vmlinux
```

### ARC HS38 default configuration (matches "nsim_hs_defconfig")
```bash
mdb -nsim -toggle=include_local_symbols=1 -profile -prop=cpunum=0 -av2hs -mmuv4 -Xrtc -Xatomic -Xtimer0 -Xtimer1 -Xmpyd -Xqmpyh -Xdiv_rem -toggle=deadbeef=1 -prop=nsim_mem-dev=uart0,base=0xc0fc1000,irq=24 -prop=mmu_pagesize=8192 -prop=mmu_super_pagesize=2097152 -prop=mmu_stlb_entries=16 -prop=mmu_ntlb_ways=4 -prop=mmu_ntlb_sets=128 -icache=16384,64,2,o -dcache=16384,64,4,o -prop=nsim_isa_aps_feature=1 -prop=nsim_isa_num_actionpoints=4 -prop=nsim_isa_ll64_option=1 -run -cl vmlinux
```

# Real hardware (ASIC/FPGA) via JTAG
## Command lines
* Single-core (either single-core HW or the first core of multi-core HW)
```bash
### Ashling Opella-XD
mdb -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -nooptions -OK -memxfersize=0x8000 vmlinux

### Digilent
mdb -digilent -prop=dig_speed=10000000 vmlinux
```

* Dual-core SMP (first 2 cores of mutil-core HW)
```bash
### Ashling Opella-XD
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 vmlinux
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 vmlinux
mdb -multifiles=core0,core1 -OK

### Digilent
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 vmlinux
mdb -pset=2 -psetname=core1 -digilent -prop=download=2 vmlinux
mdb -multifiles=core0,core1 -OK
```

* Quad-core SMP (first 4 cores of mutil-core HW)
```bash
### Ashling Opella-XD
mdb -pset=1 -psetname=core0 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -memxfersize=0x8000 vmlinux
mdb -pset=2 -psetname=core1 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 vmlinux
mdb -pset=3 -psetname=core2 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 vmlinux
mdb -pset=4 -psetname=core3 -DLL=opxdarc.so -prop=jtag_frequency=12MHz -prop=jtag_optimise=1 -prop=download=2 vmlinux
mdb -multifiles=core0,core1,core2,core3 -OK

### Digilent
mdb -pset=1 -psetname=core0 -digilent -prop=dig_speed=10000000 vmlinux
mdb -pset=2 -psetname=core1 -digilent -prop=download=2 vmlinux
mdb -pset=3 -psetname=core2 -digilent -prop=download=2 vmlinux
mdb -pset=4 -psetname=core3 -digilent -prop=download=2 vmlinux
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

* **-prop=download=2** is required to let MDB know that this core will re-use elf loaded for other core

* To escape specification of full path to **opxdarc.so** create a symlink to the .so in **MW_HOME/MetaWare/arc/bin** like this:
```bash
cd __path_to_opellaxdforarc_installation__
ln -s $PWD/opxdarc.so $MW_HOME/MetaWare/arc/bin/opxdarc.so
```