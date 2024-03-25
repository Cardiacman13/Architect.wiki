Enabling Zram :

```sh
sudo pacman -S zram-generator
exec_log "echo -e '[zram0]\nzram-size = ram / 4\ncompression-algorithm = zstd\nswap-priority = 10\nfs-type = swap' | sudo tee -a /etc/systemd/zram-generator.conf" "$(eval_gettext "Enabling Zram")"
```

So in zram-generator.conf we have : 

```
[zram0]
zram-size = ram / 4
compression-algorithm = zstd
swap-priority = 10
fs-type = swap
```

