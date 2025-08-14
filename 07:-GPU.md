## 🎮 GPU Drivers & Virtualization Setup

This section provides complete driver installation and configuration steps for NVIDIA, Intel, AMD, and virtual machine environments (QEMU, VirtualBox).

---

## 🖥️ NVIDIA Drivers

### 1. Clean NVIDIA Drivers

```sh
sudo pacman -Rns \
  nvidia \
  nvidia-lts \
  nvidia-dkms \
  nvidia-settings \
  nvidia-utils \
  opencl-nvidia \
  libvdpau \
  lib32-libvdpau \
  lib32-nvidia-utils \
  egl-wayland \
  dxvk-nvapi-mingw \
  libxnvctrl \
  lib32-libxnvctrl \
  vulkan-icd-loader \
  lib32-vulkan-icd-loader \
  lib32-opencl-nvidia \
  opencl-headers \
  lib32-nvidia-dev-utils-tkg \
  lib32-opencl-nvidia-dev-tkg \
  nvidia-dev-dkms-tkg \
  nvidia-dev-egl-wayland-tkg \
  nvidia-dev-settings-tkg \
  nvidia-dev-utils-tkg \
  opencl-nvidia-dev-tkg
```

---

### 2. Install NVIDIA Open Drivers & Codecs

```sh
sudo pacman -S \
  nvidia-open-dkms \
  nvidia-utils \
  lib32-nvidia-utils \
  nvidia-settings \
  vulkan-icd-loader \
  lib32-vulkan-icd-loader \
  egl-wayland \
  opencl-nvidia \
  lib32-opencl-nvidia \
  libvdpau-va-gl \
  libvdpau \
  libva-nvidia-driver
```

---

### 3. Enable NVIDIA Power Services

```sh
sudo systemctl enable nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service
```

---

### 4. Configure NVIDIA Kernel Options

Create `/etc/modprobe.d/nvidia.conf`:

```conf
options nvidia NVreg_UsePageAttributeTable=1 \
    NVreg_InitializeSystemMemoryAllocations=0 \
    NVreg_DynamicPowerManagement=0x02 \
    NVreg_RegistryDwords=RMIntrLockingMode=1 \
    NVreg_EnableS0ixPowerManagement=1
```

NVreg_UsePageAttributeTable=1 (Default 0) - Activating the better memory management method (PAT). The PAT method creates a partition type table at a specific address mapped inside the register and utilizes the memory architecture and instruction set more efficiently and faster. If your system can support this feature, it should improve CPU performance.

NVreg_InitializeSystemMemoryAllocations=0 (Default 1) - Disables clearing system memory allocation before using it for the GPU. Potentially improves performance, but at the cost of increased security risks. Write "options nvidia NVreg_InitializeSystemMemoryAllocations=1" in /etc/modprobe.d/nvidia.conf, if you want to return the default value. Note: It is possible to use more memory (?)

NVreg_DynamicPowerManagement=0x02 - Enables the use of dynamic power management for Turing generation mobile cards, allowing the dGPU to be powered down during idle time.

NVreg_RegistryDwords=RMIntrLockingMode=1 (default 0) - enables experimental switch for better frame-pacing this mainly improves it for high refresh rate monitors with VRR or VR headsets.

Note: This only works for PRIME configurations if your dGPU is controlling anexternal monitor.

For example: At 240Hz each frame is expected every 4ms. But if a 1ms task—say, in the kernel or on the GSP — runs when a frame is about to be displayed, it can delay the rendering. Instead of a neat sequence at T+4ms, T+8ms, T+12ms, the frames might appear at T+4ms, T+9ms, T+12ms, etc. This shows how even small delays can shift frame timing, potentially impacting smooth display output.

NVreg_EnableS0ixPowerManagement=1 (default 0) Enables S0ix for the NVIDIA GPU: lets the device enter deep, low-power idle states while the system uses s2idle (the S0 low-power idle path), reducing battery drain—especially on laptops with recent Intel/AMD platforms and Turing/Ampere/Ada GPUs

---

### 5. Early Module Loading

```sh
sudo sed -i '/^MODULES=(/ s/)/ nvidia nvidia_modeset nvidia_uvm nvidia_drm)/' /etc/mkinitcpio.conf
sudo mkinitcpio -P
```

---

### 6. Auto-Rebuild Initramfs on Driver Update

Create `/etc/pacman.d/hooks/nvidia.hook`:

```ini
[Trigger]
Operation=Install
Operation=Upgrade
Operation=Remove
Type=File
Target=usr/lib/modprobe.d/nvidia.conf
Target=usr/lib/modules/*/extramodules/nvidia.ko.*
Target=usr/lib/modules/*/nvidia.ko.*

[Action]
Description=Update Nvidia module in initcpio (for DRM KMS)
When=PostTransaction
NeedsTargets
Exec=/bin/sh -c \"if command -v mkinitcpio >/dev/null 2>&1; then \
  mkinitcpio -P; \
elif command -v /usr/lib/booster/regenerate_images >/dev/null 2>&1; then \
  /usr/lib/booster/regenerate_images; \
elif command -v dracut-rebuild >/dev/null 2>&1; then \
  dracut-rebuild; \
else \
  printf '\\033[31m The initramfs generator was not found, please update initramfs manually\\033[0m\\n'; \
fi\"
```

---

### 7. Enable NVIDIA Power Management

Create `/etc/udev/rules.d/80-nvidia-pm.rules`:

```udev
ACTION=="add|bind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
TEST=="power/control", ATTR{power/control}="auto"

ACTION=="remove|unbind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
TEST=="power/control", ATTR{power/control}="on"
```

---

## 💻 Intel Hybrid GPU Support

Install Intel GPU drivers for laptops with NVIDIA+Intel hybrid setups:

```sh
sudo pacman -S \
  intel-media-driver \
  intel-gmmlib \
  onevpl-intel-gpu
```

---

## 🔵 Intel GPU Drivers (Desktop or Hybrid)

```sh
sudo pacman -S \
  mesa \
  lib32-mesa \
  vulkan-intel \
  lib32-vulkan-intel \
  vulkan-icd-loader \
  lib32-vulkan-icd-loader \
  intel-media-driver \
  intel-gmmlib \
  onevpl-intel-gpu \
  vulkan-mesa-layers \
  libva-mesa-driver \
  lib32-libva-mesa-driver \
  mesa-vdpau \
  lib32-mesa-vdpau
```

---

## 🔴 AMD GPU Drivers

```sh
sudo pacman -S \
  mesa \
  lib32-mesa \
  vulkan-radeon \
  lib32-vulkan-radeon \
  vulkan-icd-loader \
  lib32-vulkan-icd-loader \
  libva-mesa-driver \
  lib32-libva-mesa-driver \
  vulkan-mesa-layers \
  mesa-vdpau \
  lib32-mesa-vdpau
```

### Optional: Install ROCm

```sh
sudo pacman -S rocm-opencl-runtime rocm-hip-runtime
```

---

## 🖥️ Virtual Machines (VM)

### Detect Virtualization Environment

```sh
sudo pacman -S virt-what
vm="$(sudo virt-what)"
```

---

### Common VM Graphics Support

```sh
sudo pacman -S \
  vulkan-swrast \
  lib32-vulkan-swrast \
  vulkan-icd-loader \
  lib32-vulkan-icd-loader
```

---

### VirtualBox Guest Additions

```sh
if [[ ${vm} =~ (^|[[:space:]])virtualbox($|[[:space:]]) ]]; then
  sudo pacman -S virtualbox-guest-utils
  sudo systemctl enable vboxservice
  sudo VBoxClient-all
else
  sudo pacman -S spice-vdagent qemu-guest-agent
fi
```

---

### Clean Up Detection Tool

```sh
sudo pacman -Rns virt-what
```

--- 

✅ Your GPU and virtualization drivers are now installed and fully configured.