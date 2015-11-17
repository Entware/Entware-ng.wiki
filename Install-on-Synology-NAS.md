## Introduction

Models with arm & intel processors are [supported](http://forum.synology.com/wiki/index.php/What_kind_of_CPU_does_my_NAS_have). DSM version must be 3.2 or higher. Use armv5 installer for Marvell Kirkwood mv6282 cpu, you can use armv7 installer for newer arm cpu's. Although armv7 repo was compiled with cortex-a9 optimization it was successfully tested on  Marvell Armada XP based NAS. 

## Deploying Entware-ng

Create a folder on your hdd (outside rootfs)
```
mkdir -p /volume1/@entware-ng/opt

```
Make sure that /opt folder is empty (Optware is not installed), we will **remove** /opt folder with its contents at this step.

Create a symlink /opt to this folder
```
rm -rf /opt
ln -sf /volume1/@entware-ng/opt /opt
```

Another option is to use `mount -o bind` instead of creating symlink:

```
mkdir -p /opt
mount -o bind /volume1/@entware-ng/opt /opt
```

Run install script 

for armv5 - `wget -O - http://entware.zyxmon.org/binaries/armv5/installer/entware_install.sh | /bin/sh`

for armv7 - `wget -O - http://entware.zyxmon.org/binaries/armv7/installer/entware_install.sh | /bin/sh`

for x86-32 - `wget -O - http://entware.zyxmon.org/binaries/x86-32/installer/entware_install.sh | /bin/sh`

for x86-64 -  `wget -O - http://entware.zyxmon.org/binaries/x86-64/installer/entware_install.sh | /bin/sh`

**Now edit `/etc/rc.local` file with a text editor** and insert strings

```
/bin/ln -sf /volume1/@entware-ng/opt /opt
```

or
```
mkdir -p /opt
mount -o bind /volume1/@entware-ng/opt /opt
```

and
```
/opt/etc/init.d/rc.unslung start
```
in the end of this file. The last line ensures that Entware servises will be started at boot.

**Add the following line in the end of `/root/.profile` file.**

```
. /opt/etc/profile
```

Reboot your NAS.


## Tips

Firmware update erases `/opt` folder. You should deploy Entware-ng outside of rootfs and create symlink to `/opt`. After firmware update you may need to edit `/etc/rc.local` and `/root/.profile` files once more.
