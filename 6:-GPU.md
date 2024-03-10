
# GPU install and configuration

## AMD

Install amd opensource drivers : 
```sh
pacman -S mesa lib32-mesa
vulkan-radeon
lib32-vulkan-radeon
vulkan-icd-loader
lib32-vulkan-icd-loader
libva-mesa-driver
lib32-libva-mesa-driver
```

Codecs :
```sh
pacman -S mesa-vdpau
lib32-mesa-vdpau
rocm-opencl-runtime
rocm-hip-runtime
```

## Intel

Install intel opensource drivers : 
```sh
mesa
lib32-mesa
vulkan-intel
lib32-vulkan-intel
vulkan-icd-loader
lib32-vulkan-icd-loader
intel-media-driver
intel-gmmlib
intel-media-driver
onevpl-intel-gpu
```

```
mesa-vdpau
lib32-mesa-vdpau
gstreamer-vaapi
libva-mesa-driver
lib32-libva-mesa-driver
```

## NVIDIA

Uninstall nvidia drivers :
```sh
nvidia
nvidia-lts
nvidia-dkms
nvidia-settings
nvidia-utils
opencl-nvidia
libvdpau
lib32-libvdpau
lib32-libvdpau
lib32-nvidia-utils
egl-wayland
dxvk-nvapi-mingw
libxnvctrl
lib32-libxnvctrl
vulkan-icd-loader
lib32-vulkan-icd-loader
lib32-opencl-nvidia
opencl-headers
lib32-nvidia-dev-utils-tkg
lib32-opencl-nvidia-dev-tkg
nvidia-dev-dkms-tkg
nvidia-dev-egl-wayland-tkg
nvidia-dev-settings-tkg
nvidia-dev-utils-tkg
opencl-nvidia-dev-tkg
```

Install nvidia drivers : 
```sh
nvidia-dkms
nvidia-utils
lib32-nvidia-utils
nvidia-settings
vulkan-icd-loader
lib32-vulkan-icd-loader
egl-wayland
opencl-nvidia
lib32-opencl-nvidia
libvdpau-va-gl
libvdpau
```

Enable services:

```sh
sudo systemctl enable nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service nvidia-powerd.service
```

Enable boot options:

```sh
echo -e 'options nvidia NVreg_UsePageAttributeTable=1 NVreg_InitializeSystemMemoryAllocations=0 NVreg_DynamicPowerManagement=0x02' | sudo tee -a /etc/modprobe.d/nvidia.conf
echo -e 'options nvidia_drm modeset=1 fbdev=1' | sudo tee -a /etc/modprobe.d/nvidia.conf
```

Early load Nvidia module : 

```sh
sudo sed -i '/^MODULES=(/ s/)$/ nvidia nvidia_modeset nvidia_uvm nvidia_drm)/' /etc/mkinitcpio.conf
```

### laptop Intel/Nvidia

Install : 
```sh
intel-media-driver
intel-gmmlib
onevpl-intel-gpu
nvidia-prime
```

### NVIDIA-ALL /!\ Advanced users only /!\

<img src="https://github.com/Cardiacman13/tuto-archlinux-fr/blob/main/assets/images/LOGO-A1RM4X-2K.png" width="30" height="30"> [ Never struggle again with Nvidia drivers on Linux! NVIDIA ALL by TkG on Arch / Arch based distros ](https://www.youtube.com/watch?v=QW2XGMAu6VE)

Ask if you want to install [`nvidia-all`](https://github.com/Frogging-Family/nvidia-all) :

```sh
git clone https://github.com/Frogging-Family/nvidia-all.git
cd nvidia-all
makepkg -si
```