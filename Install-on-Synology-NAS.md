## Introduction

Models with arm & intel processors are [supported](http://forum.synology.com/wiki/index.php/What_kind_of_CPU_does_my_NAS_have). DSM version must be 3.2 or higher. Use armv5 installer for Marvell Kirkwood mv6282 cpu, you can use armv7 installer for newer cpu's.

## Deploying Entware-ng

How to install it?

Create a folder on your hdd (outside rootfs)
```
mkdir -p /volume1/@entware-ng/opt
```
Create a symlink /opt to this folder
```
mkdir -p /opt
ln -sf /volume1/@entware-ng/opt /opt
```
Run install script 

for armv5 - `wget -O - http://entware.zyxmon.org/binaries/armv5/installer/entware_install.sh | /bin/sh`

for armv7 - `wget -O - http://entware.zyxmon.org/binaries/armv7/installer/entware_install.sh | /bin/sh`

for x86-32 - `wget -O - http://entware.zyxmon.org/binaries/x86-32/installer/entware_install.sh | /bin/sh`

for x86-64 -  `wget -O - http://entware.zyxmon.org/binaries/x86-64/installer/entware_install.sh | /bin/sh`


## Tips

Firmware update erases `/opt` folder. You can deploy Entware-ng outside of rootfs and create symlink to `/opt`:
```
/opt/etc/init.d/rc.unslung stop
mkdir /volume1/@entware-ng
mv /opt /volume1/@entware-ng/
/bin/ln -sf /volume1/@entware-ng/opt /opt
```
Now edit `/etc/rc.local` file with a text editor and insert `/bin/ln -sf /volume1/@entware-ng/opt /opt` string before `/opt/etc/init.d/rc.unslung start`.