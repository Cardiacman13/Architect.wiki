## NVIDIA

### Remove existing/legacy NVIDIA drivers
```sh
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

### Install recommended NVIDIA open modules and codecs
```sh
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

### Enable NVIDIA services
```sh
sudo systemctl enable nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service
```

### Configure NVIDIA boot/module options
Create `/etc/modprobe.d/nvidia.conf`:
```conf
# NVIDIA kernel module parameters for optimized performance and Wayland support

options nvidia NVreg_UsePageAttributeTable=1 \
    NVreg_InitializeSystemMemoryAllocations=0 \
    NVreg_DynamicPowerManagement=0x02 \
    NVreg_RegistryDwords=RMIntrLockingMode=1

options nvidia_drm modeset=1
```

### Early load NVIDIA modules (mkinitcpio)
```sh
sudo sed -i '/^MODULES=(/ s/)$/ nvidia nvidia_modeset nvidia_uvm nvidia_drm)/' /etc/mkinitcpio.conf
sudo mkinitcpio -P
```

### Setup pacman hook to regenerate initramfs on driver change
Create `/etc/pacman.d/hooks/nvidia.hook`:
```ini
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

### Enable runtime power management for NVIDIA (udev rule)
Create `/etc/udev/rules.d/80-nvidia-pm.rules`:
```udev
ACTION=="add|bind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
    ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
    TEST=="power/control", ATTR{power/control}="auto"

ACTION=="remove|unbind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
    ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
    TEST=="power/control", ATTR{power/control}="on"
```

### Tune system performance (sysctl)
Create `/etc/sysctl.d/99-architect-kernel.conf`:
```conf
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
```

Apply:
```sh
sudo sysctl --system
```

---

### Laptop (Intel + NVIDIA Hybrid)

Install Intel support packages:
```sh
pacman -S \
intel-media-driver \
intel-gmmlib \
onevpl-intel-gpu
```