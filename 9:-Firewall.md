## Firewalld Setup Guide

### Introduction

Firewalld is a firewall management tool that provides a dynamic and flexible way to manage incoming and outgoing network traffic. This guide will walk you through the installation and configuration of Firewalld on your system.

### Installation

```sh
# Install Firewalld and its dependencies
sudo pacman -S --needed firewalld python-pyqt5 python-capng
```

- **Firewalld**: A firewall management tool that supports both IPv4 and IPv6 firewall settings.
- **Python-PyQt5**: Python bindings for Qt libraries, used by Firewalld's graphical configuration tools.
- **Python-Capng**: A library that provides Python bindings for libcap-ng, used for managing POSIX capabilities.

### Enable and Start Firewalld

```sh
# Enable and start the Firewalld service
sudo systemctl enable --now firewalld.service
```

- **Enable**: Configures Firewalld to start automatically at boot.
- **--now**: Immediately starts the Firewalld service.

### Configure Firewalld

By default, Firewalld may open access to certain services. You can customize the configuration to suit your needs.

#### Remove Default rules

```sh
# Remove the default authorized SSH service
sudo firewall-cmd --remove-service=ssh --permanent

# Remove the default authorized DHCPv6-client service
sudo firewall-cmd --remove-service=dhcpv6-client --permanent
```

- **Remove SSH**: Disables the default rule allowing SSH access. You can re-enable it if needed.
- **Remove DHCPv6-client**: Disables the default rule allowing DHCPv6 client access.