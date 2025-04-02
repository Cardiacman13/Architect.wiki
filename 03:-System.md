## 🧠 Kernel Headers and Sysctl Performance Tuning

### 📦 Install Kernel Headers
To ensure compatibility with kernel modules and drivers, Architect installs the correct headers for all detected kernels.

```bash
for kernel in /boot/vmlinuz-*; do
    [ -e "${kernel}" ] || continue
    kernel_headers+=("$(basename "${kernel}" | sed -e 's/vmlinuz-//')-headers")
done

sudo pacman -S --needed "${kernel_headers[@]}"
```

- **Purpose**: Required to build modules and ensure kernel compatibility.

---

### ⚙️ Apply Sysctl Performance Tweaks
Architect applies a range of kernel tweaks to improve system responsiveness and memory management for desktop usage.

```bash
sudo tee /etc/sysctl.d/99-architect-kernel.conf > /dev/null << 'EOF'
# Kernel performance and memory tuning for desktop systems

vm.swappiness = 100
vm.vfs_cache_pressure = 50
vm.dirty_bytes = 268435456
vm.dirty_background_bytes = 67108864
vm.dirty_writeback_centisecs = 1500
vm.page-cluster = 0
kernel.nmi_watchdog = 0
kernel.unprivileged_userns_clone = 1
kernel.printk = 3 3 3 3
kernel.kptr_restrict = 2
kernel.kexec_load_disabled = 1
net.core.netdev_max_backlog = 4096
fs.file-max = 2097152
fs.xfs.xfssyncd_centisecs = 10000
kernel.split_lock_mitigate = 0
EOF

sudo sysctl --system
```

- Tweaks target swap behavior, file caching, logging verbosity, and performance-critical subsystems.

---

## 🖥️ Shell Configuration

### 🔁 Add Useful Aliases
Architect pre-defines helpful aliases for system maintenance and recovery:

```bash
alias fix-key='sudo rm /var/lib/pacman/sync/* && sudo rm -rf /etc/pacman.d/gnupg/* && sudo pacman-key --init && sudo pacman-key --populate && sudo pacman -Sy --noconfirm archlinux-keyring && sudo pacman --noconfirm -Su'
alias update-arch='${AUR}'
alias update-grub='sudo grub-mkconfig -o /boot/grub/grub.cfg'
alias reinstall-all-pkg='sudo pacman -S  $(pacman -Qnq)'
```

- **fix-key**: Repairs broken keyrings and updates packages.
- **update-arch**: Uses the selected AUR helper (`yay` or `paru`).
- **update-grub**: Regenerates the GRUB config.
- **reinstall-all-pkg**: Reinstalls all installed packages.

---

### 💬 Add Aliases to Shell Config
Architect adds the aliases to the shell config based on your default shell.

- `.bashrc` for Bash
- `.zshrc` for Zsh
- `~/.config/fish/config.fish` for Fish

```bash
for i in "${alias[@]}"; do
    if ! grep -q "${i}" "${HOME}/.bashrc"; then
        echo "${i}" >>"${HOME}/.bashrc"
    fi

done
```

---

### 🐚 Select & Configure Default Shell
Architect allows the user to select and configure the default shell environment.

#### Bash (default)
```bash
touch ~/.bashrc
```

#### Zsh
```bash
sudo pacman -S --needed zsh zsh-completions
chsh -s /usr/bin/zsh
```
Optionally install Oh My Zsh:
```bash
git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh
cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
```

#### Fish
```bash
sudo pacman -S --needed fish
chsh -s /usr/bin/fish
fish -c 'fish_update_completions'
fish -c 'set -U fish_greeting'
mkdir -p ~/.config/fish
touch ~/.config/fish/config.fish
```

Aliases are added to the appropriate config file depending on shell.

---

## 🔵 Bluetooth

Architect offers optional Bluetooth support:

```bash
sudo pacman -S --needed bluez bluez-utils bluez-plugins
sudo systemctl enable --now bluetooth.service
```

- **bluez**: Core Bluetooth stack
- **bluez-utils**: CLI tools like `bluetoothctl`
- **bluez-plugins**: Additional features

---

## 🧰 Bootloader Configuration (GRUB)

### ✅ Check for GRUB Installation
```bash
if command -v grub-mkconfig >/dev/null; then
    echo "GRUB is installed."
else
    echo "GRUB is not installed. Please install it."
fi
```

### 🔁 Create Pacman Hook for GRUB Updates
```bash
sudo mkdir -p /etc/pacman.d/hooks
sudo tee /etc/pacman.d/hooks/grub.hook > /dev/null << 'EOF'
[Trigger]
Type = File
Operation = Install
Operation = Upgrade
Operation = Remove
Target = usr/lib/modules/*/vmlinuz

[Action]
Description = Updating GRUB configuration ...
When = PostTransaction
Exec = /usr/bin/grub-mkconfig -o /boot/grub/grub.cfg
EOF
```

### 🧭 Enable OS Prober for Dual-Boot
```bash
sudo pacman -S os-prober
sudo sed -i 's/#\s*GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
sudo os-prober
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### 📸 Enable Btrfs Snapshots Support with GRUB
If using Btrfs, Architect installs `grub-btrfs` and `timeshift`.

```bash
sudo pacman -S timeshift grub-btrfs timeshift-autosnap
sudo systemctl enable cronie.service
sudo systemctl enable grub-btrfsd
sudo sed -i 's|ExecStart=/usr/bin/grub-btrfsd --syslog /.snapshots|ExecStart=/usr/bin/grub-btrfsd --syslog --timeshift-auto|' /etc/systemd/system/multi-user.target.wants/grub-btrfsd.service
```

This ensures snapshots are detected and shown in the GRUB menu at boot.