## 🧰 AUR Helper Installation (Yay / Paru)

The Arch User Repository (AUR) allows users to install community-maintained packages. This guide sets up Yay or Paru, the two most widely used AUR helpers.

---

### 1. Install Git

Git is required to clone AUR repositories.

```sh
sudo pacman -S --noconfirm --needed git
```

---

### 2. Choose an AUR Helper

Prompt the user to choose between Yay or Paru:

```sh
read -rp "Which AUR helper do you want to install? (yay/paru): " choice
choice="${choice,,}"  # Normalize input to lowercase
```

---

### 3. Clone and Install the Selected Helper

#### If Yay is selected:

```sh
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si --noconfirm
cd ..
rm -rf yay-bin
```

#### If Paru is selected:

```sh
git clone https://aur.archlinux.org/paru-bin.git
cd paru-bin
makepkg -si --noconfirm
cd ..
rm -rf paru-bin
```

---

### 4. Configure Yay

If Yay was installed, apply these settings:

```sh
yay -Y --gendb               # Generate AUR database
yay -Y --devel --save        # Track development packages
sed -i 's/"sudoloop": false,/"sudoloop": true,/' ~/.config/yay/config.json
```

- `sudoloop`: Prevents multiple password prompts.
- `--devel`: Auto-updates Git-based AUR packages.

---

### 5. Configure Paru

If Paru was installed, apply these settings:

```sh
paru --gendb  # Generate AUR database

# Enable optional features in Paru config
sudo sed -i 's/#BottomUp/BottomUp/' /etc/paru.conf
sudo sed -i 's/#SudoLoop/SudoLoop/' /etc/paru.conf
sudo sed -i 's/#CombinedUpgrade/CombinedUpgrade/' /etc/paru.conf
sudo sed -i 's/#UpgradeMenu/UpgradeMenu/' /etc/paru.conf
sudo sed -i 's/#NewsOnUpgrade/NewsOnUpgrade/' /etc/paru.conf
sudo sh -c 'echo "SkipReview" >> /etc/paru.conf'
```

- `BottomUp`: Print search results from bottom to top. AUR results will be printed first.
- `SudoLoop`: Keeps sudo active.
- `CombinedUpgrade`: During sysupgrade, paru will first perform a refresh, then show
its combined menu of repo and AUR packages that will be upgraded. Then after
reviewing the PKGBUILDs, the repo and AUR upgrade will start with no need
for manual intervention.
- `UpgradeMenu`: Show a detailed list of updates in a similar format to pacman's VerbosePkgLists
option.
- `NewsOnUpgrade`: Print new news during sysupgrade.
- `SkipReview`: Skip the review process.

---

The AUR helper is now installed and configured. You can install packages using `yay -S <pkg>` or `paru -S <pkg>` depending on your choice.