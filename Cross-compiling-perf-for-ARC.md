Based on Buildroot's http://git.buildroot.net/buildroot/tree/package/perf/perf.mk

```bash
cd tools/perf
export ARCH=arc
export CROSS_COMPILE=arc-linux-uclibc-
make NO_LIBAUDIT=1 NO_NEWT=1 NO_GTK2=1 NO_LIBPERL=1 NO_LIBPYTHON=1 WERROR=0 ASCIIDOC= NO_BACKTRACE=1 NO_LIBELF=1 NO_DWARF=1
```
With more recent kernels (I guess it might be 4.9 and above) the following could be used for building perf with SNPS pre-built toolchains:
```bash
make NO_LIBELF=1 NO_JVMTI=1
```

To build statically add to command line `LDFLAGS=-static`