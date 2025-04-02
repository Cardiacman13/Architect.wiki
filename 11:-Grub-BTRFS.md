## 📸 Timeshift + GRUB-Btrfs Integration (Snapshots)

Enable automatic Btrfs snapshots and boot integration using **Timeshift**, **grub-btrfs**, and **timeshift-autosnap**.

---

### 📦 Install Required Packages

```sh
yay -S timeshift grub-btrfs timeshift-autosnap
```

---

### 🕒 Enable Scheduled Snapshots

```sh
sudo systemctl enable --now cronie.service
```

---

### 🔁 Enable GRUB Btrfs Daemon

```sh
sudo systemctl enable --now grub-btrfsd
```

---

### ⚙️ Configure grub-btrfsd for Timeshift

```sh
sudo sed -i 's|ExecStart=/usr/bin/grub-btrfsd --syslog /.snapshots|ExecStart=/usr/bin/grub-btrfsd --syslog --timeshift-auto|' /usr/lib/systemd/system/grub-btrfsd.service
```