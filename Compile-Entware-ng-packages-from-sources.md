### Install Dependancies

Entware-ng uses OpenWrt Buildroot, please [install it's dependencies](http://wiki.openwrt.org/doc/howto/buildroot.exigence#install_procedure_on_linux) first.

### Clone repo

```
git clone https://github.com/Entware-ng/Entware-ng.git
cd Entware-ng
```

### Update package feeds

```
./scripts/feeds update
./scripts/feeds install -a
```

### Pick a supported platform

...by copying buildroot config file from `configs` folder. Example below uses MIPS platform config:
```
cp ./configs/mipselsf.config .config
```

### Rebuild repo

```
make 
```

Please refer [OpenWrt buildroot documentation](http://wiki.openwrt.org/about/toolchain) for more details.
 