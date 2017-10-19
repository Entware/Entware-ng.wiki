## Introduction

[Rtorrent](https://github.com/rakshasa/rtorrent) is a lightweight console BitTorrent client. It's in active development more then 10 years and show better performance then TransmissionBT. This how-to describes how to use it with [rutorrent](https://github.com/Novik/ruTorrent) to get uTorrent-like web interface. 

![rutorrent WebUI](http://www.tribalmixes.com/skins/munkyn/rutorrent-scree.jpg)


## Requirements

* No lighttpd/rtorrent/rutorrent packages was installed before, previous configs may interfere with new ones.
* (Optional) ability to open some TCP/UDP ports to control rtorrent from internet and\or to simplify peers connections. 

## Installation

We prepared a packages, which simplifies installation and configuration rtorrent and it's WebUI:
```
opkg install rtorrent-easy-install
```
Script will ask you some basic questions about desired configuration:
```
#### Welcome to rtorrent easy installation script!
We assuming no lighttpd/rtorrent/rutorrent was installed before!
Please, answer a few question to configure torrent client.
Default aswers given in [brackets], just hit Enter to accept it.
Type "username:password" if you want to protect Web UI or hit Enter to leave password protection disabled []: yourusername:yourpassword ENTER
Which port should be used by web interface? [81]: ENTER (it's better to leave it 81)
Enter (maximal) download speed in KB/s [2048]: ENTER or 0 (zero) for unlimited download speed
Enter (maximal) upload speed in KB/s [2048]: ENTER or 0 (zero) for unlimited upload speed
Enter folder name on USB drive where torrent content should be stored [/opt/torrents]: /mnt/sda1/rutorrent ENTER (or other path on your system)
Done! You may open 51411-51412 TCP/UDP ports on your router to facilitate uploading/donwloading. It's not necessary but recommended.
Rutorrent web UI will be available at following URL: http://router-ip-address:81/rutorrent
Do you wish to start torrent client? [y]: ENTER
Starting lighttpd... done.
Starting rtorrent... done.
``` 

## Using rTorrent

Open WebUI `http:<device IP>:81/rutorrent` and control download jobs.

## Notes
To work need to do some steps:

1. after run from /opt/sbin the ./lighttpd -f /opt/etc/lighttpd/lighttpd.conf I found some errors. 
2. go to "/opt/etc/lighttpd/conf.d" and then rename all conf to bkp exept one 99 and result is there:

elrengo@RT-AC3100:/opt/etc/lighttpd/conf.d# ls -l
-rw-r--r-- 1 elrengo root 935 Apr 19 09:03 20-auth.conf.bkp
-rw-r--r-- 1 elrengo root 39 Apr 19 09:03 20-authn_file.conf
-rw-r--r-- 1 elrengo root 4363 Apr 19 09:03 30-fastcgi.conf.bkp
-rw-r--r-- 1 elrengo root 1349 Apr 19 09:03 30-scgi.conf.bkp
-rw-rw-rw- 1 elrengo root 814 Apr 30 15:11 99-rtorrent-fastcgi-scgi-auth.conf

3. When I run again I found these error:

elrengo@RT-AC3100:/opt/sbin# ./lighttpd -f /opt/etc/lighttpd/lighttpd.conf
2017-05-11 17:55:20: (plugin.c.227) dlopen() failed for: /opt/lib/lighttpd/mod_authn_file.so /opt/lib/lighttpd/mod_authn_file.so: cannot open shared object file: No such file or directory

4. Then install this package: opkg install lighttpd-mod-authn_file
5. Then launch lighttpd by running: /opt/etc/init.d/S80lighttpd start

## Links

* rtorrent project - https://github.com/rakshasa/rtorrent
* rutorrent WebUI - https://github.com/Novik/ruTorrent
* How-to by @TeHashX - https://www.hqt.ro/rutorrent-on-asuswrt-router-through-entware/