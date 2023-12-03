#### Printers
- Essentials

```
sudo pacman -S --needed ghostscript gsfonts cups cups-filters cups-pdf system-config-printer avahi
sudo systemctl enable --now avahi-daemon cups
```

- Drivers

```
sudo pacman -S --needed foomatic-db-engine foomatic-db foomatic-db-ppds foomatic-db-nonfree foomatic-db-nonfree-ppds gutenprint foomatic-db-gutenprint-ppds
```

- HP Printers
    
```
yay -S --needed python-pyqt5 hplip
```

- Epson Printers
    
```
yay -S --needed epson-inkjet-printer-escpr epson-inkjet-printer-escpr2
```