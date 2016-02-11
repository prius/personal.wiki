### How to connect to disk via webdav
```
sudo apt-get install davfs2
mkdir ~/Yandex.Disk.webdav/
sudo mount -t davfs https://webdav.yandex.ru ~/Yandex.Disk.webdav/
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
yandex-disk status && find ~/Downloads/ ~/Images/ -type f -iregex '.*\.\(png\|gif\|jpg\|jpeg\|bmp\|webm\)' -exec mv {} ~/Yandex.Disk/images/ \;
```