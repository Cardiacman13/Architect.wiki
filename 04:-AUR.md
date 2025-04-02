<hr>
<h2>🧰 AUR Helper (Yay / Paru)</h2>
<p>The <a href="https://aur.archlinux.org/"><strong>Arch User Repository (AUR)</strong></a> is a community-driven repository that provides user-submitted packages not available in the official Arch repos. This guide helps you install and configure an <strong>AUR helper</strong> to manage AUR packages easily — either <strong>Yay</strong> or <strong>Paru</strong>.</p>
<hr>
<h3>📦 Step 1: Install Git</h3>
<p>Git is required to clone the AUR helper repository:</p>
<pre><code class="language-sh">sudo pacman -S --noconfirm --needed git
</code></pre>
<hr>
<h3>🤔 Step 2: Choose Your AUR Helper</h3>
<p>You'll be prompted to choose between <code inline="">yay</code> or <code inline="">paru</code>. The input is converted to lowercase to avoid errors:</p>
<pre><code class="language-sh">read -rp "Which AUR helper do you want to install? (yay/paru): " choice
choice="${choice,,}"
</code></pre>
<hr>
<h3>⬇️ Step 3: Clone and Install the Selected AUR Helper</h3>
<h4>➤ If you chose <strong>Yay</strong>:</h4>
<pre><code class="language-sh">git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si --noconfirm    # Compile and install yay from its PKGBUILD
cd ..
rm -rf yay-bin             # Clean up the cloned folder
</code></pre>
<h4>➤ If you chose <strong>Paru</strong>:</h4>
<pre><code class="language-sh">git clone https://aur.archlinux.org/paru-bin.git
cd paru-bin
makepkg -si --noconfirm
cd ..
rm -rf paru-bin
</code></pre>
<hr>
<h3>⚙️ Step 4: Post-Installation Configuration</h3>
<h4>🔧 For Yay:</h4>
<pre><code class="language-sh">yay -Y --gendb                 # Generate a local AUR database
yay -Y --devel --save          # Automatically track development packages

# Enable sudo password persistence
sed -i 's/"sudoloop": false,/"sudoloop": true,/' ~/.config/yay/config.json
</code></pre>
<h4>🔧 For Paru:</h4>
<pre><code class="language-sh">paru --gendb                                # Generate local AUR database

# Enable useful features in /etc/paru.conf
sudo sed -i 's/#BottomUp/BottomUp/' /etc/paru.conf
sudo sed -i 's/#SudoLoop/SudoLoop/' /etc/paru.conf
sudo sed -i 's/#CombinedUpgrade/CombinedUpgrade/' /etc/paru.conf
sudo sed -i 's/#UpgradeMenu/UpgradeMenu/' /etc/paru.conf
sudo sed -i 's/#NewsOnUpgrade/NewsOnUpgrade/' /etc/paru.conf
sudo sh -c 'echo "SkipReview" &gt;&gt; /etc/paru.conf'
</code></pre>
<hr>
<h3>✅ Feature Summary</h3>

Feature | Description
-- | --
SudoLoop | Keeps sudo session active throughout the operation
CombinedUpgrade | Shows official and AUR package upgrades in a single list
UpgradeMenu | Adds an interactive menu during package upgrades
BottomUp | Upgrades dependencies before their parent packages
SkipReview | Skips reviewing PKGBUILDs before installing
NewsOnUpgrade | Displays Arch news during upgrade (e.g. breaking changes or important info)


<hr>
<p>Would you like the next section (like <strong>Software</strong>, <strong>Firewall</strong>, or <strong>Sound</strong>) done in the same format?</p></body></html><!--EndFragment-->
</body>
</html>Absolutely! Here's the **rewritten AUR Helper wiki section in English** with full comments and clear structure for your Architect documentation:

---

## 🧰 AUR Helper (Yay / Paru)

The [**[Arch User Repository (AUR)](https://aur.archlinux.org/)**](https://aur.archlinux.org/) is a community-driven repository that provides user-submitted packages not available in the official Arch repos. This guide helps you install and configure an **AUR helper** to manage AUR packages easily — either **Yay** or **Paru**.

---

### 📦 Step 1: Install Git

Git is required to clone the AUR helper repository:

```sh
sudo pacman -S --noconfirm --needed git
```

---

### 🤔 Step 2: Choose Your AUR Helper

You'll be prompted to choose between `yay` or `paru`. The input is converted to lowercase to avoid errors:

```sh
read -rp "Which AUR helper do you want to install? (yay/paru): " choice
choice="${choice,,}"
```

---

### ⬇️ Step 3: Clone and Install the Selected AUR Helper

#### ➤ If you chose **Yay**:

```sh
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si --noconfirm    # Compile and install yay from its PKGBUILD
cd ..
rm -rf yay-bin             # Clean up the cloned folder
```

#### ➤ If you chose **Paru**:

```sh
git clone https://aur.archlinux.org/paru-bin.git
cd paru-bin
makepkg -si --noconfirm
cd ..
rm -rf paru-bin
```

---

### ⚙️ Step 4: Post-Installation Configuration

#### 🔧 For Yay:

```sh
yay -Y --gendb                 # Generate a local AUR database
yay -Y --devel --save          # Automatically track development packages

# Enable sudo password persistence
sed -i 's/"sudoloop": false,/"sudoloop": true,/' ~/.config/yay/config.json
```

#### 🔧 For Paru:

```sh
paru --gendb                                # Generate local AUR database

# Enable useful features in /etc/paru.conf
sudo sed -i 's/#BottomUp/BottomUp/' /etc/paru.conf
sudo sed -i 's/#SudoLoop/SudoLoop/' /etc/paru.conf
sudo sed -i 's/#CombinedUpgrade/CombinedUpgrade/' /etc/paru.conf
sudo sed -i 's/#UpgradeMenu/UpgradeMenu/' /etc/paru.conf
sudo sed -i 's/#NewsOnUpgrade/NewsOnUpgrade/' /etc/paru.conf
sudo sh -c 'echo "SkipReview" >> /etc/paru.conf'
```

---

### ✅ Feature Summary

| Feature              | Description                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| `SudoLoop`           | Keeps `sudo` session active throughout the operation                        |
| `CombinedUpgrade`    | Shows official and AUR package upgrades in a single list                    |
| `UpgradeMenu`        | Adds an interactive menu during package upgrades                            |
| `BottomUp`           | Upgrades dependencies before their parent packages                          |
| `SkipReview`         | Skips reviewing PKGBUILDs before installing                                 |
| `NewsOnUpgrade`      | Displays Arch news during upgrade (e.g. breaking changes or important info) |
