## Upgrade script

You can upgrade existing [Qnapware](https://github.com/zyxmon/qnapware) packages by running upgrade script.
```
wget -qO - https://github.com/zyxmon/qnapware | sh
```


## Details 

Script will do following steps:

* Shut down running Entware services,
* Save a list of installed packages and remove them,
* Deploy new package manager and basic files,
* Install packages which was previously installed.


## Important notes

Please keep in mind:

* Upgrade will abort if you are logged on via ssh/telnetd daemon from Qnapware. This services will be stopped during upgrade.
* Some of packages may need to be re-configured after upgrade, you may (optionally) backup valuable info from /opt folder before upgrade.

