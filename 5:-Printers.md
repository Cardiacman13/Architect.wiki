## Printer

### Essentials

```sh
# Install essential packages for printer support
sudo pacman -S --needed ghostscript gsfonts cups cups-filters cups-pdf system-config-printer avahi

# Enable and start the Avahi daemon and CUPS services
sudo systemctl enable --now avahi-daemon cups
```

- **Ghostscript**: Provides an interpreter for the PostScript language and PDF files.
- **GSfonts**: A set of fonts for Ghostscript.
- **CUPS**: The Common Unix Printing System, which provides a modular printing system for Unix-like operating systems.
- **Avahi**: Facilitates service discovery on a local network, useful for network printers.

### Drivers

```sh
# Install printer drivers and related packages for various printer models
sudo pacman -S --needed foomatic-db-engine foomatic-db foomatic-db-ppds foomatic-db-nonfree foomatic-db-nonfree-ppds gutenprint foomatic-db-gutenprint-ppds
```

- **Foomatic**: A database-driven system for integrating free software printer drivers with common spoolers.
- **Gutenprint**: High-quality printer drivers for Unix-like operating systems.

### HP Printers

```sh
# Install HP printer drivers and dependencies using Yay (AUR helper)
yay -S --needed python-pyqt5 hplip
```

- **HPLIP**: The HP Linux Imaging and Printing system, which provides support for HP printers and scanners.
- **Python-PyQt5**: A set of Python bindings for Qt libraries, required by HPLIP.

### Epson Printers

```sh
# Install Epson printer drivers using Yay (AUR helper)
yay -S --needed epson-inkjet-printer-escpr epson-inkjet-printer-escpr2
```

- **Epson Inkjet Printer Drivers**: Provides support for Epson inkjet printers.

### Firewall Configuration (Optional)

If you are using `firewalld`, you need to open the necessary ports for network printing:

```sh
# Open the IPP service (port 631) for network printing
sudo firewall-cmd --permanent --add-service=ipp

# Enable local printer discovery via mDNS
sudo firewall-cmd --permanent --add-service=mdns

# Reload the firewall configuration to apply changes
sudo firewall-cmd --reload
```

- **IPP**: Internet Printing Protocol, used for network printing.
- **mDNS**: Multicast DNS, used for local network service discovery.
