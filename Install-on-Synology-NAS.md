## Introduction

Which models are supported? Which prerequisites?

## Deploying Entware-ng

How to install it?

## Tips

Firmware update erases `/opt` folder. You can deploy Entware-ng outside of rootfs and create symlink to `/opt`:
```
/opt/etc/init.d/rc.unslung stop
mkdir /volume1/@entware-ng
mv /opt /volume1/@entware-ng/
/bin/ln -sf /volume1/@entware-ng/opt /opt
```
Now edit `/etc/rc.local` file with a text editor and insert `/bin/ln -sf /volume1/@entware-ng/opt /opt` string before `/opt/etc/init.d/rc.unslung start`.