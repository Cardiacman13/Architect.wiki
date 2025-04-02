Parfait, voici une version retravaillée de cette page dans le style propre, clair et structuré que tu veux pour le wiki Architect :

---

## 🧱 Archinstall Setup Guide <a name="archinstall"/>

> ⚙️ *Before running the Architect script, you must first install your base Arch Linux system. This guide walks you through that using `archinstall`.*

---

### 🎥 Recommended Video Tutorial

<img src="https://github.com/Cardiacman13/tuto-archlinux-fr/blob/main/assets/images/LOGO-A1RM4X-2K.png" width="30" height="30">

**[[Install Arch like a boss with A1RM4X — Full video guide](https://youtu.be/56u5tddLxCI?si=0DKyfDp7hQGTfLny)](https://youtu.be/56u5tddLxCI?si=0DKyfDp7hQGTfLny)**  
> A beginner-friendly video that walks you through using `archinstall` efficiently.

---

### 📶 Connect to Wi-Fi (if needed)

If you're using a laptop or machine without Ethernet, connect to Wi-Fi before launching the installer:

```sh
iwctl
```

Then, in the interactive prompt:

```sh
station wlan0 connect YOUR-WIFI-NAME
```

> Replace `YOUR-WIFI-NAME` with the actual **SSID** of your network.

Type your password, then:

```sh
quit
```

---

### 🚀 Launch the Archinstall Installer

Arch now includes a user-friendly guided installer. Launch it with:

```sh
archinstall
```

You’ll be guided through disk partitioning, bootloader, locale, user creation, and kernel selection.

---

### 🖼️ Example Screenshot

![Archinstall Interface](https://github.com/Cardiacman13/Architect/assets/83916775/0d2aa280-5802-49c3-b8c7-b5f713e0c475)

---

✅ Once Arch is installed and rebooted, you can clone and run the **Architect script** to configure your desktop environment, drivers, software, and more.
