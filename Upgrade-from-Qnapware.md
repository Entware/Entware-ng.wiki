## Upgrade script

You can upgrade existing [Qnapware](https://github.com/zyxmon/qnapware) packages by running upgrade script.
```
wget -qO - http://entware.zyxmon.org/binaries/other/qnapware-to-entware-ng.sh | sh
```


## Details 

Script will install packages that were previously installed in Qnapware.


## Important notes

Please keep in mind:

* All packages need to be re-configured after upgrade. You can manually transfer config files from Qnapware. Keep in mind that Qnapware binaries used `/Apps/opt` prefix which is replaced by `/opt` now.
* After transferring and checking configs you can remove Qnapware from QNAP "App Center".

