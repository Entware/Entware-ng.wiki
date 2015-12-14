## Introduction

Entware-ng can be installed using QPKG system. Download [this package](http://pkg.entware.net/binaries/other/Entware-ng_0.96.qpkg) and install it from App Center. Please remove Optware if it was installed. Entware cannot be used simultaneously with Optware.

This package will autodetect NAS platform and deploy appropriate Entware binaries. Following platforms are supported:
* armv5 (x19),
* armv7 (x31, x41 - models x31/x31+),
* x86-32,
* x86-64.

On Intel based devices with 64-bit kernel you can manually choose between x64 and x32 feed by installing one of the this packages:
* http://pkg.entware.net/binaries/x86-32/installer/Entware-ng_0.96.qpkg
* http://pkg.entware.net/binaries/x86-64/installer/Entware-ng_0.96.qpkg
