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