## Welcome to the Entware-ng!

This is software repository for embedded devices like routers or network attached storages. About 1800 packages are available at moment of writing this article. You can browse it at:

* armv5 - http://entware.zyxmon.org/binaries/armv5/Packages.html
* armv7 - http://entware.zyxmon.org/binaries/armv7/Packages.html
* mipsel - http://entware.zyxmon.org/binaries/mipsel/Packages.html
* x86-32 - http://entware.zyxmon.org/binaries/x86-32/Packages.html
* x86-64 - http://entware.zyxmon.org/binaries/x86-64/Packages.html

Feel free to ask new packages [here](https://github.com/Entware-ng/Entware-ng/issues), if your request will be supported by one or more users, it will be added to repo. Be ready to provide a feedback about package you asked before.

There no any central forum for Entware-ng users, different devices are discussing in several threads:

* asuswrt-merlin and asuswrt - http://www.snbforums.com/forums/asus-wireless.37
* TomatoUSB - http://www.linksysinfo.org/index.php?forums/tomato-firmware.33
* wl500g - http://wl500g.info/forum.php
* QNAP - http://forum.qnap.com/viewforum.php?f=351 (registration is needed),
* Synology - http://forum.synology.com/enu/viewtopic.php?f=40&t=95346
* Russian discussion - http://forums.zyxmon.org/viewtopic.php?f=5&t=5240

## History

It was founded as [Entware project](https://github.com/Entware/entware/) to offer an alternative to very outdated [Optware](https://en.wikipedia.org/wiki/Optware) packages. Within five years of development a several Entware forks was born to run on NASes, PCs and new ARM routers. Now x86, x64, MIPS, ARMv5 and ARMv7 forks are merged into Entware-ng. It's maintained by the same team as Entware before.


## Installation 

See `Install on...` from right column to find out how to use Entware-ng on your device. If you are using some unlisted device, make sure the few very basic requirements are met:

* ARMv5, ARMv7, MIPSEL, x86 or x64 platform,
* rewritable `/opt` folder (as a part of rootfs or external drive),
* ability to run `/opt/etc/init.d/rc.unslung start` after boot and `/opt/etc/init.d/rc.unslung stop` before shutdown.


## Internals

Entware-ng uses OpenWrt buildroot to compile packages. Some of packages are came from OpenWrt, others are unique. We syncs our sources with OpenWrt feeds and update our own packages approx. once per month, catching bugs and adding some enhancements all time between syncs.

Some information about toolchains:
* MIPS feed uses GCC 4.8.5, uClibc-ng 1.0.8 and kernel 2.6.22.19 slightly modified in wl500g project,
* ARMv7 feed uses GCC 4.8.5, Glibc 2.22 and vanilla 2.6.36 LTS kernel,
* ARMv5, x86, x64 feeds are on GCC 4.8.5, Glibc 2.22 and vanilla 2.6.32 LTS kernel.

Every binary from repo uses no any libraries outside of `/opt` folder. No any kernel modules are provided as long as it may be (and will do!) incompatible with current firmware. 


## Credits

We wish to say thanks to 