## Introduction

[Pyload](http://pyload.org/) is a full featured download manager for many One-Click-Hoster, container formats like DLC, video sites or just plain http/ftp links.


## Requirements

It's strongly recommended to run it on devices with 128MB+ RAM and swap file. Pyload is written in Python and consumes quite big amount of RAM. The killer feature of pyload is download files from share hostings like Megaupload or 4shared.com. Use other download tools if you are don't need it.


## Installation

```
opkg install pyload duktape python-crypto python-imglib tesseract
```

## Configuration

Type:
```
pyload --configdir=/opt/var/pyload
```
and answer a few basic questions about desired configuration. If you are not sure, just hit `Enter`. Please, choose `threaded` backend type when pyload will ask for server type.


## Using Pyload

Start pyload:
```
/opt/etc/init.d/S51pyload start
```
and open `http://<device IP>:8000` after couple of minutes. First start of pyload is quite long, it will refresh existing plugins and restart.

## Links

* Pyload - https://github.com/pyload/pyload
* Screencast. Configuring SSL WebUI - https://asciinema.org/a/24685
* How-to by @TeHashX - https://www.hqt.ro/pyload-download-manager-through-entware/