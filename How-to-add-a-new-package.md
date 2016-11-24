#Prerequisites

###Meet OpenWrt dependencies
First setup an environment that meets [OpenWrt buildroot](https://wiki.openwrt.org/about/toolchain) dependencies as can be fond in [OpenWrt build system installation](https://wiki.openwrt.org/doc/howto/buildroot.exigence). This is because Entware-ng is a modified OpenWrt environment.

###Setup Entware-ng
Then setup Entware-ng by cloning its repository:

`$ git clone https://github.com/Entware-ng/Entware-ng.git`

`$ cd Entware-ng`

###Setup the configuration for the target device
By copying a ready-made file name `.config` from folder `configs`. In this example the target is a Asus RT-N56U, which contains a `MIPS` based processor, that processor required the bytes to be ordered in little endian (`el`), and the processor doesn't contain a floating point unit (FPU), that is why floating point operations need to be done in software (`sf`). This all means you need the configs file that is named `mipselsf`:

`$ cp configs/mipselsf.config .config`

###Prepare build environement
The full execution op OpenWRT Buildroot environment a.k.a. rebuild repo a.k.a. `make` in folder ./Entware-ng is not necessary. You only need:

`$ make tools/install`

`$ make toolchain/install`

`$ make target/compile`

Note: I'm not sure whether this `target/compile` step is necessary, its in the [OpenWrt build one package from scratch](https://wiki.openwrt.org/doc/howto/build.a.package) instructions.

###Compile test package
Now you should be ready to compile an individual package. For starters test the package usbreset:
`$ make package/usbreset/install`

When everything succeeds your package ends up in a subfolder of the Entware-ng "bin" folder. For this mipselsf based example, you should find the .ipk file at bin/mipselsf-uClibc/packages:
`$ ls bin/mipselsf-uClibc/packages | grep usbreset`
`usbreset_4_mipselsf.ipk`

Your first package is successfully made. Now it's time to ... 

#Create your own package
For starters read [OpenWrt creating packages](https://wiki.openwrt.org/doc/howto/build.a.package) and use one of the Makefiles that is already in the Entware-ng or OpenWrt repository, and modify that file to your needs.