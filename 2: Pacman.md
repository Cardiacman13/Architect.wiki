
# Pacman Configuration

## Pacman

Uncomment this line in `/etc/pacman.conf` file :
```sh
Color
VerbosePkgLists
ParallelDownloads = 5 
```

## Multithread Compilation

Edit `MAKEFLAGS` variables to this `MAKEFLAGS="-j$(nproc)"` in `/etc/makepkg.conf` file.

## Reflector mirrorlist

Retrieve the 5 fastest mirrors from the 20 fastest of the 100 mirrors detected. and save it in `/etc/pacman.d/mirrorlist` file.
Update the system with the new mirrorlist.

```sh
sudo reflector --verbose --score 100 --latest 20 --fastest 5 --sort rate --save /etc/pacman.d/mirrorlist
sudo pacman -Syyu
``



