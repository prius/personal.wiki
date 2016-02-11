### How to connect to disk via webdav
```
sudo apt-get install davfs2 || sudo pacman -S davfs2
mkdir ~/Yandex.Disk.webdav/
sudo mount -t davfs -o uid=${USER} https://webdav.yandex.ru ~/Yandex.Disk.webdav/
```

### Yandex disk client
Instructions are here: https://yandex.ru/support/disk/cli-clients.xml

Config should be in file `~/.config/yandex-disk/config.cfg`

It should have the following line:

```
exclude-dirs="not4sync"
```

### Move images to Yandex.Disk by cron task
```
PATH='/usr/lib/qt4/bin:/usr/local/sbin:/usr/local/bin:/usr/bin:/opt/android-sdk/platform-tools:/opt/android-sdk/tools:/usr/bin/vendor_perl:/usr/bin/core_perl:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games'
SHELL=/bin/bash

* * * * * yandex-disk status && find ~/Downloads/ ~/Images/ -maxdepth 1 -type f -iregex '.*\.\(png\|gif\|jpg\|jpeg\|bmp\|webm\)' -exec mv {} ~/Yandex.Disk/images/ \;
```