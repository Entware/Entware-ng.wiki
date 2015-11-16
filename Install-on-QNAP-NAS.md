## Introduction

Entware-ng can be installed using QPKG system. Download [this package](http://entware.zyxmon.org/binaries/other/Entware-ng_0.96.qpkg) and install it from Web interface.

This package will autodetect NAS platform and deploy appropriate Entware binaries. Following platforms are supported:
* armv5,
* armv7,
* x86-32,
* x86-64.

On Intel based devices you can manually chose between x64 and x32 feed by installing one of the this packages:
* http://entware.zyxmon.org/binaries/x86-32/installer/Entware-ng_0.96.qpkg
* http://entware.zyxmon.org/binaries/x86-64/installer/Entware-ng_0.96.qpkg

## Upgrading from Qnapware

You can upgrade from previously used [Qnapware](https://github.com/zyxmon/qnapware) by:
```
wget -O - http://entware.zyxmon.org/binaries/other/qnapware-to-entware-ng.sh | /bin/sh
```

Some of packages need to be re-configured. Qnapware used `/Apps/opt` prefix which is replaced by `/opt` now.