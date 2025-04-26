## 📦 Install Useful Packages

This guide installs a curated selection of useful packages to improve your desktop experience, multimedia playback, power management, system monitoring, and file system compatibility.

---

### 1. 🎞️ Multimedia Support

Install essential GStreamer plugins and video acceleration drivers for full multimedia compatibility.

```sh
sudo pacman -S \
    gstreamer \
    gst-plugins-bad \
    gst-plugins-base \
    gst-plugins-ugly \
    gst-plugin-pipewire \
    gstreamer-vaapi \
    gst-plugins-good \
    gst-libav \
    libva-mesa-driver \
    lib32-libva-mesa-driver \
    mesa-vdpau \
    lib32-mesa-vdpau
```

- `gstreamer` and plugins: Media backend required for many players and browsers.
- `gstreamer-vaapi`, `mesa-vdpau`, `libva`: Enable GPU-accelerated playback on Intel, AMD, and NVIDIA cards.

---

### 2. ⚙️ System Utilities

Useful command-line and desktop utilities for performance, system info, and desktop support.

```sh
sudo pacman -S \
    fwupd \
    xdg-utils \
    rebuild-detector \
    xdg-desktop-portal \
    xdg-desktop-portal-gtk \
    fastfetch \
    power-profiles-daemon \
    hunspell \
    hunspell-fr \
    btop \
    duf \
    p7zip \
    unrar \
    bash-completion \
    ffmpegthumbs \
    man-db \
    man-pages
```
```sh
yay -S downgrade joystickwake # or paru
```

- `fwupd`: Firmware updates from LVFS (used in GNOME Settings).
- `xdg-utils`, `xdg-desktop-portal`: Required for desktop environment integration.
- `downgrade`: Rollback any package version easily.
- `fastfetch`: Terminal system info tool.
- `power-profiles-daemon`: Manage Balanced / Performance / Power Saver modes.
- `btop`, `duf`: Modern system and disk usage monitors.
- `bash-completion`: Autocompletion for the terminal.
- `man-db`, `man-pages`: Manual pages for commands and packages.
- `joystickwake` : Suppressing screen blankers while joystick activity is detected.

---

### 3. 🔤 Fonts

Install additional fonts to improve application rendering, emoji support, and terminal aesthetics.

```sh
sudo pacman -S \
    ttf-dejavu \
    ttf-liberation \
    ttf-meslo-nerd \
    noto-fonts-emoji \
    adobe-source-code-pro-fonts \
    otf-font-awesome \
    ttf-droid
```

- `ttf-meslo-nerd`: Best for terminal and development (supports Powerline, icons).
- `noto-fonts-emoji`: Complete emoji set for modern web/apps.
- `source-code-pro`: Ideal monospace font for editors like VSCode.

---

### 4. 💾 Filesystem Support

Install tools to manage additional or foreign filesystems such as NTFS or exFAT.

```sh
sudo pacman -S \
    ntfs-3g \
    fuse2 \
    fuse2fs \
    fuse3 \
    exfatprogs
```

- `ntfs-3g`: Full NTFS read/write support.
- `exfatprogs`: Read/write for modern SD cards, USB drives.
- `fuse`: Userspace mounting support required by tools like AppImage, rclone, etc.

---

### 5. 🧬 Btrfs Extra Tools (Optional)

For users with Btrfs filesystems, install these maintenance and visualization tools:

```sh
sudo pacman -S \
    btrfs-progs \
    btrfs-assistant \
    btrfs-du \
    btrfsmaintenance
```

- `btrfs-assistant`: GUI tool to manage snapshots, balance, and health.
- `btrfs-du`: Visual tool to display per-subvolume size.
- `btrfsmaintenance`: Automates defragmentation, scrub, and balance tasks.

---

This package setup ensures a complete, efficient, and modern Arch Linux desktop.