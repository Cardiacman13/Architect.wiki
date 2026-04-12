## ⚙️ Pacman and Makepkg Configuration Guide

> Configure the package manager for better performance, usability, and automation.

---

### 🎨 Enable Features in Pacman

```sh
# Enable color output in pacman
sudo sed -i 's/^#Color$/Color/' /etc/pacman.conf

# Enable verbose package lists
sudo sed -i 's/^#VerbosePkgLists$/VerbosePkgLists/' /etc/pacman.conf

# Enable the multilib repository for 32-bit library support
sudo sed -i '/^#\[multilib\]/,/^#Include = \/etc\/pacman.d\/mirrorlist/ s/^#//' /etc/pacman.conf
```

- **🎨 Color Output**: Makes Pacman output easier to read.
- **📦 Verbose Lists**: Shows detailed package lists during install/upgrade.
- **⚡ Parallel Downloads**: Boosts speed by downloading multiple packages at once.
- **🍭 ILoveCandy**: Adds a fun visual animation while downloading.
- **🔀 Multilib Repo**: Enables 32-bit support on 64-bit systems.

---

### ⚒️ Configure Makepkg for Compilation

```sh
# Use all CPU cores to speed up compilation
sudo sed -i 's/#MAKEFLAGS=\"-j2\"/MAKEFLAGS=\"-j$(nproc)\"/' /etc/makepkg.conf
```

- **MAKEFLAGS**: Improves build times by using all available processor threads.

---

### 🔄 Full System Update

```sh
# Perform a full system update
sudo pacman -Syyu --noconfirm
```

- **🧩 Updates All Packages**: Ensures your system is fully up to date.

---

### 🧰 Install Pacman Tools

```sh
# Install pacman-contrib for tools like paccache
sudo pacman -S pacman-contrib --noconfirm
```

- **pacman-contrib**: Adds tools like `paccache` to help manage your package cache.

---

### ♻️ Enable Automatic Cache Cleaning

```sh
# Enable automatic cleaning of old packages
sudo systemctl enable paccache.timer
```

- **paccache.timer**: Automatically clears old versions to save space.
