<html>
<body>
<hr>
<h2>🎮 Software Installation and Configuration</h2>
<blockquote>
<p>This section allows you to install your favorite apps by category and automatically configure post-installation tweaks.</p>
</blockquote>
<hr>
<h3>📁 Software Categories</h3>

Category | Applications
-- | --
💻 Desktop | Discord, Telegram, Spotify, LibreOffice (EN/FR), OnlyOffice, VS Code, Kazam
🧰 System | OpenRGB, Arch Update
🖌️ Image Editors | Gimp, Krita, Inkscape, Blender
🎥 Video | Kdenlive, OBS Studio, VLC, MPV
🌐 Browsers | Firefox (EN/FR), Brave, Chromium, Vivaldi, Chrome, Edge
🎮 Gaming | Steam, Lutris, Heroic Launcher, Prism Launcher, ProtonUp, GOverlay, Gamemode


<hr>
<h3>🧩 Install Selected Software</h3>
<p>You will be prompted to select software from each category. Use numbers, ranges (<code inline="">1-3</code>), or <code inline="">all</code> to install everything in that group.</p>
<p>Example:</p>
<pre><code class="language-sh">yay -S discord firefox vlc steam
</code></pre>
<hr>
<h3>🛠️ Post-Installation Automation</h3>
<p>The script auto-configures services depending on selected software.</p>
<hr>
<h4>🔄 Arch Update</h4>
<pre><code class="language-sh">systemctl --user enable arch-update.timer
arch-update --tray --enable
</code></pre>
<hr>
<h4>🧱 VirtualBox</h4>
<pre><code class="language-sh">sudo usermod -aG vboxusers $USER
sudo systemctl enable vboxweb.service
</code></pre>
<hr>
<h4>🧪 Virt-Manager</h4>
<pre><code class="language-sh">sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
sudo systemctl enable --now libvirtd
</code></pre>
<p>Enable socket permissions:</p>
<pre><code class="language-sh">sudo sed -i 's/#unix_sock_group = "libvirt"/unix_sock_group = "libvirt"/' /etc/libvirt/libvirtd.conf
sudo sed -i 's/#unix_sock_rw_perms = "0770"/unix_sock_rw_perms = "0770"/' /etc/libvirt/libvirtd.conf
</code></pre>
<p>Enable firewall ports (if <code inline="">firewalld</code> is installed):</p>
<pre><code class="language-sh">sudo firewall-cmd --permanent --add-service=libvirt
sudo firewall-cmd --permanent --add-port=5900-5999/tcp
sudo firewall-cmd --permanent --add-port=16509/tcp
sudo firewall-cmd --permanent --add-port=5666/tcp
sudo firewall-cmd --reload
</code></pre>
<hr>
<h4>⚙️ Gamemode</h4>
<pre><code class="language-sh">sudo usermod -aG gamemode $USER
</code></pre>
<p>Create config if missing:</p>
<pre><code class="language-ini">/etc/gamemode.ini
</code></pre>
<pre><code class="language-ini">[general]
reaper_freq=5
desiredgov=performance
igpu_desiredgov=powersave
igpu_power_threshold=0.3
softrealtime=off
renice=0
ioprio=0
inhibit_screensaver=1
disable_splitlock=1
</code></pre>
<hr>
<h4>🕹️ Steam Firewall Rules (if <code inline="">firewalld</code> is installed)</h4>
<pre><code class="language-sh">sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --permanent --add-port=27015-27050/udp
sudo firewall-cmd --permanent --add-port=27015-27050/tcp
sudo firewall-cmd --permanent --add-port=27000-27100/udp
sudo firewall-cmd --permanent --add-port=27031-27036/udp
sudo firewall-cmd --permanent --add-port=27036/tcp
sudo firewall-cmd --permanent --add-port=4380/udp
sudo firewall-cmd --permanent --add-port=3478/udp
sudo firewall-cmd --permanent --add-port=4379/udp
sudo firewall-cmd --permanent --add-port=27014-27030/udp
sudo firewall-cmd --reload
</code></pre>
<hr>
</body>
</html>