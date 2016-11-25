For the case where Entware-ng doesn't have the package on board that you wish to use, and your freely asked request for a new package gets declined, you have the option to create an Entware-ng package yourself.

#Prerequisites

###Meet OpenWrt dependencies
First setup an environment that meets [OpenWrt buildroot](https://wiki.openwrt.org/about/toolchain) dependencies as can be read in [OpenWrt build system installation](https://wiki.openwrt.org/doc/howto/buildroot.exigence). This is because Entware-ng is a modified OpenWrt environment.

###Setup Entware-ng
Then setup Entware-ng by cloning its repository:

    $ git clone https://github.com/Entware-ng/Entware-ng.git
    $ cd Entware-ng

###Setup the configuration for the target device
By copying a ready-made file name `.config` from folder `configs`. In this example the target is an [Asus RT-N56U](https://www.asus.com/Networking/RTN56U/). The RT-N56U contains as processor a Ralink RT3883/RT3662 SoC (`# cat /proc/cpuinfo | grep system\ type`). SoC means System on Chip. That Ralink is a cpu of model `MIPS 74Kc` (`# cat /proc/cpuinfo | grep cpu\ model`). Such a MIPS 74Kc processor requires the bytes to be in little endian (`el`) order, and doesn't contain a floating point unit (FPU), that is why floating point operations need to be done in software (`sf`). This all means you can use a ready made configuration file that is located in the `configs` folder with the name `mipselsf`:

`$ cp configs/mipselsf.config .config`

###Prepare build environement
The full execution op OpenWRT Buildroot environment a.k.a. rebuild repo a.k.a. `make` in folder ./Entware-ng is not necessary. You only need:

    $ make tools/install
    $ make toolchain/install
    $ make target/compile

Note: I'm not sure whether this `target/compile` step is necessary, its in the [OpenWrt build one package from scratch](https://wiki.openwrt.org/doc/howto/build.a.package) instructions.

###Compile test package
Now you should be ready to compile an individual package. For starters you can test `make package/.../compile` using a tiny package that hasn't got dependencies, for example `usbreset`:

    $ make package/usbreset/compile

When everything succeeds your package ends up in a subfolder of the Entware-ng "bin" folder. For this mipselsf based example, you should find the .ipk file at bin/mipselsf-uClibc/packages:

    $ ls bin/mipselsf-uClibc/packages | grep usbreset
    usbreset_4_mipselsf.ipk

When you see the ..._mipselsf.ipk output, your first package is successfully build. Now it's time to ... 

#Create your own package
##Create Makefile
For starters read [OpenWrt creating a package](https://wiki.openwrt.org/doc/howto/build.a.package) and as a reference there is [OpenWrt creating packages](https://wiki.openwrt.org/doc/devel/packages). Hint: use one of the Makefiles that is already in the Entware-ng or OpenWrt repository, and modify that file to your needs.

##Enable package in the build configuration
Next step, is that you also instruct your configuration (`.config` file) to Make the desired package. 

###Forgot to enable your package?
Without adapting your configuration file, the command `make package/xxxxx/compile` after a few seconds will enter your package folder:

     make[1] package/my_package_name/compile
     make[2] -C package/libs/toolchain compile
     make[2] -C package/SECTION/subfolder/my_package_name compile

And immediately (not build the package at all) return to your command prompt.

Or in the more verbose `make package/xxxxx/compile V=s` output this "mistake" will look like:

    make[1]: Entering directory `/Volumes/Case-sensitive/Entware-ng'
    make[2]: Entering directory `/Volumes/Case-sensitive/Entware-ng/package/libs/toolchain'
    make[2]: Leaving directory `/Volumes/Case-sensitive/Entware-ng/package/libs/toolchain'
    make[2]: Entering directory `/Volumes/Case-sensitive/Entware-ng/package/SECTION/subfolder/my_package_name'
    make[2]: Leaving directory `/Volumes/Case-sensitive/Entware-ng/package/SECTION/subfolder/my_package_name'
    make[1]: Leaving directory `/Volumes/Case-sensitive/Entware-ng'

###Enable your package in .config
A command line interactive tool that lists the new options is `$ make oldconfig`. This will list all .config options and ask a question for each newly added package. Choose `[m]` for each package you might wish to build. In case there are no new options to configure, the output will be `# configuration written to .config`.

There also is a graphical (ncurses based) tool to enable your package: `$ make menuconfig`. Make sure your package is present in packages list **and** selected `[*]` or `[M]`.

In case you prefer a non interactive command line, there is a third option. You can use this stream editor command to search for the "not set" text string and replace it with the string that will enable the make of your package:

    $ sed -ir 's/# CONFIG_PACKAGE_my_package_name is not set/CONFIG_PACKAGE_my_package_name=m/' .config

A step-by-step example for the package `ucspi-tcp`. This shows the configuration file before, the command to run the search-and-replace enable package operation, and the .config file after the change so you can verify that this change is actually made:

    $ cat .config | grep ucspi-tcp
    # CONFIG_PACKAGE_ucspi-tcp is not set
    $ sed -ir 's/# CONFIG_PACKAGE_ucspi-tcp is not set/CONFIG_PACKAGE_ucspi-tcp=m/' .config
    $ cat .config | grep ucspi-tcp
    CONFIG_PACKAGE_ucspi-tcp=m

##Optional: create startup script
You might want to start your package automatically when the router starts. For this purpose the router does execute scripts located in the folder '/opt/etc/init.d/'. Here is a point where Entware-ng is different from OpenWrt. OpenWrt also uses an 'unit.d' folder (where init is short for initialization) containing scripts. Though the OpenWrt init scripts are not compatible with Entware. OpenWrt uses 'rc.common' where Entware-ng uses "helper" scripts named 'rc.func' and 'rc.unslung' and the structure of the S00Xxx scripts are different. I am still struggling with a lack of documentation. Writing this page is to be continued...