Enabling Zram :

```sh
sudo pacman -S zram-generator
echo -e '[zram0]\nzram-size=ram\ncompression-algorithm=zstd' | sudo tee /etc/systemd/zram-generator.conf
```
    