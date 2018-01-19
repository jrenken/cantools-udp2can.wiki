### Building a toolchain for Can2Web

Can2Web runs a µCLibc based Linux with a 2.6.20 Kernel. For building software a custumized toolchain is needed. Synertronix offers on their website a buildroot and necessary patches.

#### How it works:

* download buildroot and patch. Apply patch: 
 *  http://www.synertronixx.de/download/scb9xxx/buildroot-20070607.tar.bz2
 *  http://www.synertronixx.de/download/scb9xxx/buildroot-20070607-prod60.diff

          $tar xjf buildroot-20070607.tar.bz2
          $cd buildroot
          $patch -p1 < ../buildroot-20070607-prod60.diff

* in `toolchain/uClibc/uclibc.mk` change URL to  _http://www.uclibc.org/downloads/old-releases_.
* if gdb shall also be build, in `toolchain/gdb/gdb.mk` change download URL GDB_SITE to _http://mirrors.usc.edu/pub/gnu/gdb_ or change GDB_SOURCE from _gdb-$(GDB_VERSION).tar.bz2_ to _gdb-$(GDB_VERSION)a.tar.bz2_.
* add `--disable-werror` to parameter list in `configure` (three times) 
* execute _make menuconfig_ and load `scb9520.config`
 * in `build options` adjust the entry for header file location. This is where the binaries will be placed, e.g. _$(BUILD_DIR)/staging_dir_
 * if only the toolchain is needed, deselect everything in the package selection for the target.
 * in target options deselect root file system
 * save config
* execute make: the kernel sources will be downloaded. The following build aborts with an error in `build_arm_nofpu/linux-2.6.20/scripts/unifdef.c`. Edit this file and replace `getline` by `get_line`.
* execute make again. With the above settings the generated toolchain will be placed under `build_arm_nofpu/staging_dir`. 