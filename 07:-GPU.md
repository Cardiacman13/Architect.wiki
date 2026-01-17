
## 🎮 GPU Drivers & Virtualization Setup

This section provides complete driver installation and configuration steps for NVIDIA, Intel, AMD, and virtual machine environments (QEMU, VirtualBox).

---

## 🖥️ NVIDIA Drivers

### 1. Clean Old NVIDIA Drivers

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

### 3. Enable NVIDIA Services

```sh
sudo systemctl enable nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service
```

---

### 4. Enable NVIDIA Power Management (Optional)

If you're using a laptop and your GPU is supported, you can enable NVIDIA power management (`nvidia-powerd`) for improved power efficiency.

```sh
# Check if your system is a laptop (chassis type 8-11) and if the GPU is not Turing-based
device_type="$(cat /sys/devices/virtual/dmi/id/chassis_type)"
if ((device_type >= 8 && device_type <= 11)); then
    if ! lspci -d "10de:*:030x" -vm | grep -q 'Device:\s*TU'; then
        sudo systemctl enable nvidia-powerd.service
    fi
fi
```

This step is **only enabled for laptops** with supported GPUs and **excludes Turing GPUs** (e.g., RTX 20 series).

---

### 5. Advanced Kernel Optimizations

To improve CPU performance and reduce display latency, the script applies advanced parameters to the NVIDIA kernel module.

```bash
# Create optimization config file
echo "options nvidia NVreg_UsePageAttributeTable=1 NVreg_InitializeSystemMemoryAllocations=0 NVreg_RegistryDwords=RmEnableAggressiveVblank=1 NVreg_PreserveVideoMemoryAllocations=1" | sudo tee /etc/modprobe.d/nvidia-optimizations.conf

```

* **PAT:** Improved memory management for better CPU performance.
* **Vblank Aggressive:** Reduced display latency.
* **Memory Allocations:** Faster GPU memory handling and improved suspend/resume stability.

### 6. Early Module Loading (DRM & Wayland Support)

To ensure proper resolution at boot and fix potential Wayland issues, NVIDIA modules are loaded early in the initramfs.

```bash
# Add modules to /etc/mkinitcpio.conf
# Target: MODULES=(... nvidia nvidia_modeset nvidia_uvm nvidia_drm ...)
sudo sed -i 's/^MODULES=(/MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm /' /etc/mkinitcpio.conf

# Regenerate initramfs
sudo mkinitcpio -P

```

### 7. Pacman Hook for Automatic Initramfs Rebuild

To ensure your boot image is always in sync, this hook triggers a rebuild whenever NVIDIA drivers are updated.

```bash
# Create the NVIDIA hook
sudo mkdir -p /etc/pacman.d/hooks
sudo tee /etc/pacman.d/hooks/nvidia.hook <<EOF
[Trigger]
Operation = Install
Operation = Upgrade
Operation = Remove
Type = Package
Target = nvidia-open-dkms
Target = nvidia-utils

[Action]
Description = Update NVIDIA module in initcpio
Depends = mkinitcpio
When = PostTransaction
NeedsTargets
Exec = /usr/bin/mkinitcpio -P
EOF

```

---

## 💻 Intel Hybrid GPU Support

For laptops with both NVIDIA and Intel GPUs, install the required Intel drivers:

```sh
sudo pacman -S \
  intel-media-driver \
  intel-gmmlib \
  onevpl-intel-gpu
```

---

## 🔵 Intel GPU Drivers (Desktop or Hybrid)

For Intel desktop or hybrid setups:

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

For AMD GPU setups:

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
