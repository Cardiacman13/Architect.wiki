## Software Installation and Configuration

### Define Software Categories

The software is categorized into the following lists:

- **Desktop Apps**:
  - Discord
  - Telegram
  - Spotify
  - LibreOffice (English and French)
  - OnlyOffice
  - Audacity
  - Kazam
  - Visual Studio Code (Open Source and Bin)
  - VirtualBox
  - Virt-Manager
  - CrossOver

- **System Software**:
  - OpenRGB
  - Arch Update

- **Image Editors**:
  - Gimp
  - Krita
  - Inkscape
  - Blender

- **Video Software**:
  - Kdenlive
  - OBS Studio
  - VLC
  - MPV

- **Browsers**:
  - Firefox (English and French)
  - Brave
  - Chromium
  - Vivaldi
  - Google Chrome
  - Microsoft Edge

- **Gaming Software**:
  - Steam
  - Lutris
  - Heroic Games Launcher
  - Prism Launcher
  - ProtonUp QT
  - Goverlay
  - Gamemode

### Select and Install Software

1. **Choose Software**:
   - You will be prompted to select software from each category. You can choose multiple packages by entering their corresponding numbers, ranges, or by typing "all" to select everything in the category.

2. **Install Selected Packages**:
   - The selected packages will be installed using your chosen AUR helper (Yay or Paru).

   ```sh
   # Example command to install selected packages
   yay -S package1 package2 package3
   ```

### Post-Installation Configuration

- **Arch Update**:
  - If Arch Update is selected, the `arch-update.timer` will be enabled to keep your system up-to-date.

  ```sh
  sudo systemctl --user enable arch-update.timer
  sudo arch-update --tray --enable
  ```

- **VirtualBox**:
  - If VirtualBox is selected, the current user will be added to the `vboxusers` group, and the `vboxweb.service` will be enabled.

  ```sh
  sudo usermod -aG vboxusers $(whoami)
  sudo systemctl enable vboxweb.service
  ```

- **Virt-Manager**:
  - If Virt-Manager is selected, the current user will be added to the `libvirt` and `kvm` groups, and the `libvirtd` service will be enabled.

  ```sh
  sudo usermod -aG libvirt $(whoami)
  sudo usermod -aG kvm $(whoami)
  sudo systemctl enable --now libvirtd
  ```

  - If `firewalld` is installed, relevant ports for Virt-Manager will be opened.

  ```sh
  sudo firewall-cmd --permanent --add-service=libvirt
  sudo firewall-cmd --permanent --add-port=5900-5999/tcp
  sudo firewall-cmd --permanent --add-port=16509/tcp
  sudo firewall-cmd --permanent --add-port=5666/tcp
  sudo firewall-cmd --reload
  ```

- **Gamemode**:
  - If Gamemode is selected, the current user will be added to the `gamemode` group, and a configuration file will be created.

  ```sh
  sudo usermod -aG gamemode $(whoami)
  ```

  - Example `/etc/gamemode.ini` configuration:

  ```ini
  [general]
  reaper_freq=5
  desiredgov=performance
  igpu_desiredgov=powersave
  igpu_power_threshold=0.3
  softrealtime=off
  renice=0
  ioprio=0
  inhibit_screensaver=1
  disable_splitlock=1
  ```

- **Steam**:
  - If Steam is selected and `firewalld` is installed, relevant ports for Steam will be opened.

  ```sh
  sudo firewall-cmd --permanent --add-port=80/tcp
  sudo firewall-cmd --permanent --add-port=443/tcp
  sudo firewall-cmd --permanent --add-port=27015-27050/udp
  sudo firewall-cmd --permanent --add-port=27015-27050/tcp
  sudo firewall-cmd --permanent --add-port=27000-27100/udp
  sudo firewall-cmd --permanent --add-port=27031-27036/udp
  sudo firewall-cmd --permanent --add-port=27036/tcp
  sudo firewall-cmd --permanent --add-port=4380/udp
  sudo firewall-cmd --permanent --add-port=3478/udp
  sudo firewall-cmd --permanent --add-port=4379/udp
  sudo firewall-cmd --permanent --add-port=27014-27030/udp
  sudo firewall-cmd --reload
  ```