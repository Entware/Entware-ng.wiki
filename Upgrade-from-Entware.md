You can upgrade existing Entware packages by running upgrade script.

* ARMv7 users:
```
wget -qO - http://entware.zyxmon.org/binaries/armv7/installer/entware.armv7-upgrade.sh | sh
```

* MIPS users:
```
wget -qO - http://entware.zyxmon.org/binaries/mipsel/installer/upgrade.sh | sh
```

Script will do following steps:

* Shut down running Entware services,
* Save a list of installed packages and remove them,
* Deploy new package manager and basic files,
* Install packages which was previously installed.

Please keep in mind:

* New Entware-ng MIPS feed is incompatible with old (7+ years) [MIPSr1 devices](http://tomatousb.org/doc:build-types#toc3).
* Upgrade will abort if you are logged on via ssh/telnetd daemon from Entware. This services will be stopped during upgrade.
* Some of packages may need to be re-configured after upgrade, you may (optionally) backup valuable info from /opt folder before upgrade.