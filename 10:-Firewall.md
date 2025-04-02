## 🔥 Firewalld Setup

Firewalld is a dynamic firewall manager that provides a flexible and secure way to manage network rules using zones and services.

---

### 🛠️ Installation

```sh
sudo pacman -S --needed firewalld python-pyqt5 python-capng
```

---

### ⚙️ Enable and Start the Service

```sh
sudo systemctl enable --now firewalld.service
```

---

### 🧹 Clean Default Rules

```sh
sudo firewall-cmd --remove-service=ssh --permanent
sudo firewall-cmd --remove-service=dhcpv6-client --permanent
sudo firewall-cmd --reload
```
