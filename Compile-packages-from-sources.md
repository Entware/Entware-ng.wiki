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

### Tips

You can build one package (squid in example) with all its dependencies by:
```
make package/squid/compile
```
If something goes wrong, you make turn on verbose mode by adding `V=s`:
```
make package/tmux/compile V=s
```
You can speed up compilation on multiprocessor systems by running several build threads simultaneously by adding `-jN`:
```
make -j4 package/compile
```

 