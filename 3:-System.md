## Kernel Headers and Sysctl Performance Tuning

### Install Kernel Headers

To ensure compatibility with various kernel modules and drivers, it is essential to install the correct kernel headers for all installed kernels.

```sh
# Identify and install kernel headers for all installed kernels
for kernel in /boot/vmlinuz-*; do
    [ -e "${kernel}" ] || continue
    kernel_headers+=("$(basename "${kernel}" | sed -e 's/vmlinuz-//')-headers")
done

# Install the identified kernel headers
sudo pacman -S --needed "${kernel_headers[@]}"
```

- **Kernel Headers**: Necessary for building external modules and ensuring compatibility with hardware drivers.

### Apply Sysctl Performance Tweaks

Sysctl is a tool for examining and configuring kernel parameters at runtime. You can optimize system performance by tuning these parameters.

```sh
# Create a new sysctl configuration file for performance tuning
sudo tee /etc/sysctl.d/99-architect-kernel.conf > /dev/null << 'EOF'
# Kernel performance and memory tuning for desktop systems

# Swap aggressiveness
vm.swappiness = 100

# Virtual file system cache pressure
vm.vfs_cache_pressure = 50

# Writeback thresholds
vm.dirty_bytes = 268435456
vm.dirty_background_bytes = 67108864
vm.dirty_writeback_centisecs = 1500

# Swap read-ahead pages (0 = minimal, better for SSD)
vm.page-cluster = 0

# Disable NMI watchdog
kernel.nmi_watchdog = 0

# Enable unprivileged user namespaces (containers, sandboxing)
kernel.unprivileged_userns_clone = 1

# Lower console log noise
kernel.printk = 3 3 3 3

# Restrict kernel pointer leaks
kernel.kptr_restrict = 2

# Disable kernel replacement at runtime
kernel.kexec_load_disabled = 1

# Increase network receive buffer queue
net.core.netdev_max_backlog = 4096

# Increase max open files / inode cache
fs.file-max = 2097152

# Lower frequency of XFS flusher threads
fs.xfs.xfssyncd_centisecs = 10000

# Disable Intel split-lock
kernel.split_lock_mitigate = 0
EOF

# Reload sysctl settings to apply the new configuration
sudo sysctl --system
```

- **vm.swappiness**: Controls the tendency of the kernel to move processes out of physical memory and onto the swap disk.
- **vm.vfs_cache_pressure**: Controls the tendency of the kernel to reclaim the memory used for caching of directory and inode objects.
- **vm.dirty_bytes**: Controls the amount of dirty memory at which a process generates write operations.
- **kernel.nmi_watchdog**: Disables the NMI watchdog, which can be useful for performance but may affect system stability.
- **kernel.unprivileged_userns_clone**: Allows unprivileged users to create user namespaces, useful for containers and sandboxing.
- **kernel.printk**: Reduces the verbosity of kernel messages.
- **net.core.netdev_max_backlog**: Increases the maximum number of packets that can be queued on the input side.

## Shell

### Define Useful Aliases

The following aliases are commonly useful for managing your system:

```sh
# Define commonly useful aliases
alias fix-key='sudo rm /var/lib/pacman/sync/* && sudo rm -rf /etc/pacman.d/gnupg/* && sudo pacman-key --init && sudo pacman-key --populate && sudo pacman -Sy --noconfirm archlinux-keyring && sudo pacman --noconfirm -Su'
alias update-arch='${AUR}'
alias update-grub='sudo grub-mkconfig -o /boot/grub/grub.cfg'
alias reinstall-all-pkg='sudo pacman -S  $(pacman -Qnq)'
```

- **fix-key**: Resets Pacman keys and synchronizes the package database.
- **update-arch**: Updates the system using the chosen AUR helper (Yay or Paru).
- **update-grub**: Regenerates the GRUB configuration file.
- **reinstall-all-pkg**: Reinstalls all explicitly installed packages.

### Add Aliases to Shell Configuration Files

1. **Add Aliases to `.bashrc`**:
   - Ensure the aliases are available even if the default shell is not changed.

   ```sh
   for i in "${alias[@]}"; do
       if ! grep -q "${i}" "${HOME}/.bashrc"; then
           echo "${i}" >>"${HOME}/.bashrc"
       fi
   done
   ```

### Configure Default Shell

1. **Determine Default Shell**:
   - You will be prompted to choose your default shell from Bash, Zsh, or Fish.

   ```sh
   read -rp "What is your default shell? (bash/zsh/fish): " choice
   choice="${choice,,}"
   ```

2. **Configure Bash**:
   - If Bash is your default shell, no additional configuration is needed.

   ```sh
   touch "${HOME}/.bashrc"
   ```

3. **Configure Zsh**:
   - Install Zsh and set it as the default shell.

   ```sh
   sudo pacman -S --needed zsh zsh-completions
   chsh -s "/usr/bin/zsh"
   ```

   - Optionally, install Oh-My-Zsh for additional features:

   ```sh
   git clone https://github.com/ohmyzsh/ohmyzsh.git "${HOME}/.oh-my-zsh"
   cp "${HOME}/.oh-my-zsh/templates/zshrc.zsh-template" "${HOME}/.zshrc"
   ```

4. **Configure Fish**:
   - Install Fish and set it as the default shell.

   ```sh
   sudo pacman -S --needed fish
   chsh -s "/usr/bin/fish"
   ```

   - Update Fish completions and set a greeting message:

   ```sh
   fish -c 'fish_update_completions'
   fish -c 'set -U fish_greeting'
   mkdir -p "${HOME}/.config/fish"
   touch "${HOME}/.config/fish/config.fish"
   ```

### Add Aliases to Specific Shell Configuration Files

- **Bash**: Aliases are added to `~/.bashrc`.
- **Zsh**: Aliases are added to `~/.zshrc`.
- **Fish**: Aliases are added to `~/.config/fish/config.fish`.

## Bluetooth

The second command below asks systemd to immediately start the bluetooth service, and also to activate it on every boot.

```sh
sudo pacman -S --needed bluez bluez-utils bluez-plugins
sudo systemctl enable --now  bluetooth.service
```

## Bootloader Configuration Guide

### Check for GRUB Installation

1. **Verify GRUB Installation**:
   - Ensure that GRUB is installed and being used as the bootloader.

   ```sh
   # Check if GRUB is installed
   if command -v grub-mkconfig >/dev/null 2>&1; then
       echo "GRUB is installed."
   else
       echo "GRUB is not installed. Please install GRUB first."
   fi
   ```

### Create Pacman Hook for GRUB

1. **Ensure Pacman Hook Directory Exists**:
   - Create the directory for Pacman hooks if it doesn't already exist.

   ```sh
   sudo mkdir -p /etc/pacman.d/hooks
   ```

2. **Create GRUB Regeneration Hook**:
   - Set up a Pacman hook to regenerate the GRUB configuration after kernel updates or removals.

   ```sh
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

   - This hook triggers the regeneration of the GRUB configuration file whenever a kernel is installed, upgraded, or removed.

### Enable OS Prober for Dual-Boot Detection

1. **Install OS Prober**:
   - Install the `os-prober` package to detect other operating systems for dual-boot setups.

   ```sh
   sudo pacman -S os-prober
   ```

2. **Enable OS Prober in GRUB**:
   - Enable OS prober in the GRUB configuration to automatically detect other operating systems.

   ```sh
   sudo sed -i 's/#\s*GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
   sudo os-prober
   ```

3. **Update GRUB Configuration**:
   - Regenerate the GRUB configuration to apply the changes.

   ```sh
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

### Install GRUB-Btrfs with Timeshift

1. **Install GRUB-Btrfs and Timeshift**:
   - If you are using Btrfs, you can install `grub-btrfs` and `timeshift` for better snapshot management and boot options.

   ```sh
   sudo pacman -S timeshift grub-btrfs timeshift-autosnap
   ```

2. **Enable Necessary Services**:
   - Enable the `cronie` service for scheduled tasks and `grub-btrfsd` for Btrfs support.

   ```sh
   sudo systemctl enable cronie.service
   sudo systemctl enable grub-btrfsd
   ```

3. **Configure GRUB-Btrfs for Timeshift**:
   - Modify the `grub-btrfsd` service to use Timeshift for automatic snapshots.

   ```sh
   sudo sed -i 's|ExecStart=/usr/bin/grub-btrfsd --syslog /.snapshots|ExecStart=/usr/bin/grub-btrfsd --syslog --timeshift-auto|' /etc/systemd/system/multi-user.target.wants/grub-btrfsd.service
   ```