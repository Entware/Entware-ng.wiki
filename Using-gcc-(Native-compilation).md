# General Information
gcc is included in arm* and x86* repositories. There is no gcc for mipsel repo. gcc package is considered beta in Openwrt, so it is beta in Entware. There are some limitations in gcc usage in Entware. It supports only dynamic linking. Static linking is not supported, there are no static libraries.

It is much more reliable to crosscompile binaries on a linux computer as it is described in the wiki - https://github.com/Entware-ng/Entware-ng/wiki/Compile-packages-from-sources

There are some caveats in using gcc from Entware, that are described in the following sections.

# Installation
install gcc with

```
opkg update
opkg install gcc
```

It is recommended to install busybox, make, ldd, gawk, sed packages before trying to use gcc

```
opkg install busybox ldd make gawk sed
```

Please consider installing patch, diffutils, coreutils-install packages.