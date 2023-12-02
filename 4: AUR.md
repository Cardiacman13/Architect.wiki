
# AUR helper

Ask to user what AUR helper he wants to install between `yay` and `paru`.

## yay

### Installation
```sh
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si
cd ..
rm -rf yay-bin
```

### Configuration

Set `sudoloop` to `true` in `~/.config/yay/config.json` file :
```sh
"sudoloop": true,
```

Adding support for updates of git packages :
```sh
yay -Y --gendb
yay -Y --devel --save
```

## paru

Installation :
```sh
git clone https://aur.archlinux.org/paru-bin.git
cd paru-bin
makepkg -si
cd ..
rm -rf paru-bin
```

### Configuration

Uncomment this line in `/etc/paru.conf` file :
```sh
BottomUp
SudoLoop
CombinedUpgrade
UpgradeMenu
NewsOnUpgrade
```

Add this line in `/etc/paru.conf` file :
```sh
SkipReview
```

Adding support for updates of git packages :
```sh
paru --gendb
```