## NVIDIA Drivers

### Remove Existing/Legacy NVIDIA Drivers
```sh
# Uninstall existing NVIDIA drivers and related packages to avoid conflicts
pacman -Rns \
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

### Install Recommended NVIDIA Open Modules and Codecs
```sh
# Install the recommended NVIDIA open modules and codecs for optimal performance
pacman -S \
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

### Enable NVIDIA Services
```sh
# Enable NVIDIA services for suspend, hibernate, and resume operations
sudo systemctl enable nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service
```

### Configure NVIDIA Boot/Module Options
Create `/etc/modprobe.d/nvidia.conf`:
```conf
# NVIDIA kernel module parameters for optimized performance and Wayland support

# Set various NVIDIA kernel module options for performance tuning
options nvidia NVreg_UsePageAttributeTable=1 \
    NVreg_InitializeSystemMemoryAllocations=0 \
    NVreg_DynamicPowerManagement=0x02 \
    NVreg_RegistryDwords=RMIntrLockingMode=1

# Enable modesetting for the NVIDIA DRM module
options nvidia_drm modeset=1
```

### Early Load NVIDIA Modules (mkinitcpio)
```sh
# Add NVIDIA modules to the mkinitcpio configuration for early loading
sudo sed -i '/^MODULES=(/ s/)$/ nvidia nvidia_modeset nvidia_uvm nvidia_drm)/' /etc/mkinitcpio.conf
sudo mkinitcpio -P
```

### Setup Pacman Hook to Regenerate Initramfs on Driver Change
Create `/etc/pacman.d/hooks/nvidia.hook`:
```ini
# Pacman hook to regenerate initramfs when NVIDIA drivers are installed, upgraded, or removed
[Trigger]
Operation=Install
Operation=Upgrade
Operation=Remove
Type=File
Target=etc/modprobe.d/nvidia.conf
Target=usr/src/nvidia-*/dkms.conf
Target=usr/lib/modules/*/extramodules/nvidia.ko.*
Target=usr/lib/modules/*/nvidia.ko.*

[Action]
Description=Regenerating initramfs for NVIDIA modules (Wayland/PRIME ready)
Depends=mkinitcpio
When=PostTransaction
NeedsTargets
Exec=/bin/sh -c 'while read -r trg; do case $trg in linux*) exit 0; esac; done; /usr/bin/mkinitcpio -P'
```

### Enable Runtime Power Management for NVIDIA (udev rule)
Create `/etc/udev/rules.d/80-nvidia-pm.rules`:
```udev
# Udev rule to enable runtime power management for NVIDIA devices
ACTION=="add|bind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
    ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
    TEST=="power/control", ATTR{power/control}="auto"

ACTION=="remove|unbind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
    ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
    TEST=="power/control", ATTR{power/control}="on"
```

---

### Laptop (Intel + NVIDIA Hybrid)

Install Intel support packages:
```sh
# Install Intel graphics drivers for hybrid systems
pacman -S \
intel-media-driver \
intel-gmmlib \
onevpl-intel-gpu
```

## Intel Drivers

### Install Intel Graphics Drivers and Related Packages
```sh
# Install Intel graphics drivers and related packages for optimal performance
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

## AMD Drivers

### Install AMD Graphics Drivers and Related Packages
```sh
# Install AMD graphics drivers and related packages for optimal performance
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

### Optionally Install ROCM
```sh
# Optionally install ROCM for additional AMD GPU computing capabilities
pacman -S rocm-opencl-runtime rocm-hip-runtime
```

## VM Drivers

### Install virt-what to Detect the Virtualization Environment
```sh
# Install virt-what to detect the virtualization environment
sudo pacman -S virt-what
```

### Detect the Virtualization Environment
```sh
# Detect the virtualization environment
vm="$(sudo virt-what)"
```

### Install Common VM Packages
```sh
# Install common VM packages for virtualization support
pacman -S \
vulkan-swrast \
lib32-vulkan-swrast \
vulkan-icd-loader \
lib32-vulkan-icd-loader
```

### Install VirtualBox-Specific Packages if VirtualBox is Detected
```sh
# Install VirtualBox-specific packages if VirtualBox is detected
if [[ ${vm} =~ (^|[[:space:]])virtualbox($|[[:space:]]) ]]; then
    pacman -S virtualbox-guest-utils
    sudo systemctl enable vboxservice
    sudo VBoxClient-all
else
    # Install QEMU/KVM-specific packages if not VirtualBox
    pacman -S spice-vdagent qemu-guest-agent
fi
```

### Uninstall virt-what After Use
```sh
# Uninstall virt-what after use to clean up the system
pacman -Rns virt-what
```