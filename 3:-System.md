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

By following these steps, you can ensure that your system has the necessary kernel headers installed and is optimized for performance using sysctl tweaks.
```

This wiki page provides a clear guide for installing kernel headers and applying sysctl performance tweaks, explaining each step and command to ensure users understand the process.

## Shell

Chose a shell to use in the terminal, for example `zsh`, `fish` or `bash`.

Add aliases to `~/.bashrc`, `~/.zshrc` or `~/.config/fish/config.fish` :

```sh
alias fix-key='sudo rm /var/lib/pacman/sync/* && sudo rm -rf /etc/pacman.d/gnupg/* && sudo pacman-key --init && sudo pacman-key --populate && sudo pacman -Sy --noconfirm archlinux-keyring && sudo pacman --noconfirm -Su'
alias update-arch='yay && flatpak update'
```

## Bluetooth

The second command below asks systemd to immediately start the bluetooth service, and also to activate it on every boot.

```sh
sudo pacman -S --needed bluez bluez-utils bluez-plugins
sudo systemctl enable --now  bluetooth.service
```
## os-prober

Setup os-prober if you use Grub :

Installing packages : 
`update-grub` `os-prober`

Enabling GRUB_DISABLE_OS_PROBER=false in /etc/default/grub

```sh
sudo sed -i 's/#\s*GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' '/etc/default/grub'
```

Running os-prober :

```sh
sudo os-prober
```

Updating Grub :

```sh
sudo update-grub
```