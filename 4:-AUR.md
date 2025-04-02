## AUR Helper

### Introduction

The Arch User Repository (AUR) is a community-driven repository for Arch users. This guide will help you install and configure either Yay or Paru, popular AUR helpers that simplify the process of installing and managing AUR packages.

### Install Git

```sh
# Install Git, which is required for cloning AUR repositories
sudo pacman -S --noconfirm --needed git
```

### Choose and Install AUR Helper

1. **Choose an AUR Helper**:
   - You will be prompted to choose between Yay and Paru. Both are popular AUR helpers with similar functionalities.

   ```sh
   read -rp "Which AUR helper do you want to install? (yay/paru): " choice
   choice="${choice,,}"
   ```

2. **Clone the Selected AUR Helper Repository**:

   - **Yay**:
     ```sh
     git clone https://aur.archlinux.org/yay-bin.git
     cd yay-bin
     ```

   - **Paru**:
     ```sh
     git clone https://aur.archlinux.org/paru-bin.git
     cd paru-bin
     ```

3. **Build and Install the AUR Helper**:

   ```sh
   # Build and install the AUR helper using makepkg
   makepkg -si --noconfirm
   cd ..
   ```

4. **Clean Up**:

   ```sh
   # Remove the cloned directory after installation
   rm -rf yay-bin || rm -rf paru-bin
   ```

### Configure Yay

If you chose Yay, configure it with the following commands:

```sh
# Generate the local database and configure Yay
yay -Y --gendb
yay -Y --devel --save

# Enable the SudoLoop option for Yay
sed -i 's/"sudoloop": false,/"sudoloop": true,/' ~/.config/yay/config.json
```

### Configure Paru

If you chose Paru, configure it with the following commands:

```sh
# Generate the local database and configure Paru
paru --gendb

# Enable various options in Paru's configuration file
sudo sed -i 's/#BottomUp/BottomUp/' /etc/paru.conf
sudo sed -i 's/#SudoLoop/SudoLoop/' /etc/paru.conf
sudo sed -i 's/#CombinedUpgrade/CombinedUpgrade/' /etc/paru.conf
sudo sed -i 's/#UpgradeMenu/UpgradeMenu/' /etc/paru.conf
sudo sed -i 's/#NewsOnUpgrade/NewsOnUpgrade/' /etc/paru.conf
sudo sh -c 'echo "SkipReview" >> /etc/paru.conf'
```

- **BottomUp**: Prioritizes dependencies when upgrading packages.
- **SudoLoop**: Allows Paru to prompt for sudo password when needed.
- **CombinedUpgrade**: Combines AUR and repository upgrades into a single process.
- **UpgradeMenu**: Provides a menu for selecting packages to upgrade.
- **NewsOnUpgrade**: Displays news during the upgrade process.
- **SkipReview**: Skips the review process for PKGBUILDs.