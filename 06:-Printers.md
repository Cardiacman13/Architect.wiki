## 🖨️ Printer Setup Guide

This section provides a complete setup for enabling printer support on Arch Linux, including drivers for HP and Epson printers, network discovery, and optional firewall configuration.

---

### 1. 🛠️ Essentials (CUPS and Avahi)

Install the necessary printing system, fonts, and network service discovery components:

```sh
sudo pacman -S --needed \
    ghostscript \
    gsfonts \
    cups \
    cups-filters \
    cups-pdf \
    system-config-printer \
    avahi
```

Enable and start printing and discovery services:

```sh
sudo systemctl enable --now avahi-daemon
sudo systemctl enable --now cups
```

- `ghostscript`, `gsfonts`: Required for rendering print jobs (PostScript/PDF).
- `cups`: Core printing service on Unix/Linux systems.
- `avahi-daemon`: Enables discovery of network printers (Bonjour/mDNS).
- `system-config-printer`: GUI tool for managing printers.

---

### 2. 🧩 Drivers for Common Printers

Install universal printer drivers via the Foomatic and Gutenprint frameworks:

```sh
sudo pacman -S --needed \
    foomatic-db-engine \
    foomatic-db \
    foomatic-db-ppds \
    foomatic-db-nonfree \
    foomatic-db-nonfree-ppds \
    gutenprint \
    foomatic-db-gutenprint-ppds
```

- `foomatic-db-*`: Printer driver database supporting many models.
- `gutenprint`: High-quality print drivers, especially for inkjets.

---

### 3. 🖨️ HP Printers

Install HP Linux Imaging and Printing (HPLIP) with GUI dependencies:

```sh
${AUR} -S --needed python-pyqt5 hplip
```

- `hplip`: Driver support for HP printers and all-in-one devices.
- `python-pyqt5`: Required for the HPLIP graphical tools and setup assistant.

---

### 4. 🖨️ Epson Printers

Install Epson ESC/P-R drivers from the AUR:

```sh
${AUR} -S --needed \
    epson-inkjet-printer-escpr \
    epson-inkjet-printer-escpr2
```

- `escpr`, `escpr2`: Support modern Epson printers, including EcoTank and Expression models.

---

### 5. 🔐 Firewall Configuration (Optional)

If `firewalld` is enabled on your system, allow printing services to function over the network:

```sh
# Allow IPP printing service (port 631)
sudo firewall-cmd --permanent --add-service=ipp

# Allow local discovery using mDNS
sudo firewall-cmd --permanent --add-service=mdns

# Apply changes
sudo firewall-cmd --reload
```

- `ipp`: Internet Printing Protocol, used for CUPS and most network printers.
- `mdns`: Enables detection of printers via Avahi/Bonjour.

---

✅ You now have complete printing support with drivers, GUI tools, and optional network discovery.
