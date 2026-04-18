# FASE 2 — Kickstart installer (bijgewerkt)
 
Past bij de aangepaste Fase 1 setup: Fedora 43, gebruiker `user`, 27 browser containers met profiles, dnf5 syntax.
 
---
 
## Waarom Kickstart en geen "echte ISO"
 
Een custom ISO met alle Docker images erin zou 25+ GB groot zijn (27 containers).
Fedora's Kickstart-systeem is ontworpen voor precies dit doel: een automatische installatie met je eigen configuratie.
 
**Hoe het werkt:**
 
1. Je maakt een `kickstart.cfg` tekstbestand
2. Je zet dat bestand op een USB-stick naast de standaard Fedora ISO
3. Bij het booten wijs je de installer naar dat bestand
4. Fedora installeert zichzelf, configureert alles, trekt Docker images binnen
5. Na 30-60 minuten heb je een identieke setup
---
 
## Stap 2.1 — Kickstart bestand aanmaken
 
Maak dit bestand op je host-computer (niet in de VM):
 
```bash
cat > kickstart.cfg << 'EOFKICKSTART'
#===============================================
# Browser Test Lab — Fedora 43 Kickstart
# 27 browser containers (Chrome, Firefox, Edge)
# Versies 2021–2025
#===============================================

# Basisinstellingen
lang en_US.UTF-8
keyboard --xlayouts='us','nl'
timezone Europe/Amsterdam --utc
rootpw --lock
selinux --enforcing
firewall --enabled --port=7001-7009:tcp,7101-7109:tcp,7201-7209:tcp,4401-4409:tcp,4501-4509:tcp,4601-4609:tcp

# Netwerk
network --bootproto=dhcp --device=link --activate --hostname=browserlab

# Gebruiker aanmaken (wijzig wachtwoord naar wens)
user --name=user --groups=wheel --password=browserlab --plaintext


# -----Schijfconfiguratie — wist de hele schijf
# zerombr
# clearpart --all --initlabel
# autopart --type=btrfs
# bootloader --append="rhgb quiet"
# -----Schijfconfiguratie — wist de hele schijf


# -----NIET de hele schijf wissen — dual boot met Arch
clearpart --none
part / --onpart=/dev/nvme0n1p4 --fstype=btrfs
part /boot/efi --onpart=/dev/nvme0n1p1 --noformat
bootloader --append="rhgb quiet" --location=none
# -----NIET de hele schijf wissen — dual boot met Arch


# Packages
%packages
@core
@workstation-product-environment
git
curl
wget
htop
tmux
vim
net-tools
python3
python3-pip
nodejs
npm
qemu-kvm
libvirt
virt-manager
virt-install
bridge-utils
edk2-ovmf
swtpm
swtpm-tools
open-vm-tools
open-vm-tools-desktop
# Playwright dependencies (WebKit werkt niet, maar Chromium/Firefox wel)
alsa-lib
atk
at-spi2-atk
cups-libs
libdrm
mesa-libgbm
pango
cairo
libxkbcommon
libXcomposite
libXdamage
libXfixes
libXrandr
libwayland-client
libwayland-server
nss
nspr
gtk3
libXt
enchant2
libsecret
hyphen
harfbuzz-icu
libmanette
gstreamer1-plugins-good
gstreamer1-plugins-base
woff2
gstreamer1-libav
gstreamer1-plugins-bad-free
%end

# Post-installatie script (draait als root na installatie)
%post --log=/root/kickstart-post.log

echo "=== Browser Test Lab — Post-install gestart ==="

#-----------------------------------------------
# 1. Automatische updates uitzetten (Fedora 43)
#-----------------------------------------------
# dnf-automatic bestaat niet op Fedora 43
systemctl mask dnf-automatic-install.timer 2>/dev/null || true
systemctl disable packagekit 2>/dev/null || true
systemctl mask packagekit || true

# GNOME Software updates uitzetten
mkdir -p /etc/dconf/db/local.d
cat > /etc/dconf/db/local.d/00-no-updates << 'DCONFEOF'
[org/gnome/software]
download-updates=false
allow-updates=false
DCONFEOF
dconf update || true

#-----------------------------------------------
# 2. Docker installeren (dnf5 syntax)
#-----------------------------------------------
dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

systemctl enable docker
usermod -aG docker user

#-----------------------------------------------
# 3. Libvirt/KVM inschakelen
#-----------------------------------------------
systemctl enable libvirtd
usermod -aG libvirt user

#-----------------------------------------------
# 4. Swap file aanmaken
#-----------------------------------------------
fallocate -l 8G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab

#-----------------------------------------------
# 5. Docker Compose bestand klaarzetten
#-----------------------------------------------
mkdir -p /home/user/browser-lab
cat > /home/user/browser-lab/docker-compose.yml << 'INNEREOF'
services:

  # ===================== CHROME =====================

  chrome-96:
    image: selenium/standalone-chrome:4.1.0-20211209
    container_name: chrome-96
    ports:
      - "4401:4444"
      - "7001:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2021", "all"]

  chrome-98:
    image: selenium/standalone-chrome:4.1.2-20220217
    container_name: chrome-98
    ports:
      - "4402:4444"
      - "7002:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2022", "all"]

  chrome-108:
    image: selenium/standalone-chrome:4.7.2-20221219
    container_name: chrome-108
    ports:
      - "4403:4444"
      - "7003:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2022", "all"]

  chrome-109:
    image: selenium/standalone-chrome:4.8.0-20230131
    container_name: chrome-109
    ports:
      - "4404:4444"
      - "7004:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2023", "all"]

  chrome-119:
    image: selenium/standalone-chrome:4.15.0-20231129
    container_name: chrome-119
    ports:
      - "4405:4444"
      - "7005:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2023", "all"]

  chrome-121:
    image: selenium/standalone-chrome:4.17.0-20240123
    container_name: chrome-121
    ports:
      - "4406:4444"
      - "7006:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2024", "all"]

  chrome-130:
    image: selenium/standalone-chrome:4.25.0-20241010
    container_name: chrome-130
    ports:
      - "4407:4444"
      - "7007:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2024", "all"]

  chrome-132:
    image: selenium/standalone-chrome:4.28.1-20250202
    container_name: chrome-132
    ports:
      - "4408:4444"
      - "7008:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2025", "all"]

  chrome-140:
    image: selenium/standalone-chrome:4.36.0-20251001
    container_name: chrome-140
    ports:
      - "4409:4444"
      - "7009:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["chrome", "2025", "all"]

  # ===================== FIREFOX =====================

  firefox-95:
    image: selenium/standalone-firefox:4.1.0-20211209
    container_name: firefox-95
    ports:
      - "4501:4444"
      - "7101:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2021", "all"]

  firefox-97:
    image: selenium/standalone-firefox:4.1.2-20220217
    container_name: firefox-97
    ports:
      - "4502:4444"
      - "7102:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2022", "all"]

  firefox-107:
    image: selenium/standalone-firefox:4.7.2-20221219
    container_name: firefox-107
    ports:
      - "4503:4444"
      - "7103:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2022", "all"]

  firefox-109:
    image: selenium/standalone-firefox:4.8.0-20230131
    container_name: firefox-109
    ports:
      - "4504:4444"
      - "7104:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2023", "all"]

  firefox-120:
    image: selenium/standalone-firefox:4.15.0-20231129
    container_name: firefox-120
    ports:
      - "4505:4444"
      - "7105:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2023", "all"]

  firefox-122:
    image: selenium/standalone-firefox:4.17.0-20240123
    container_name: firefox-122
    ports:
      - "4506:4444"
      - "7106:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2024", "all"]

  firefox-131:
    image: selenium/standalone-firefox:4.25.0-20241010
    container_name: firefox-131
    ports:
      - "4507:4444"
      - "7107:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2024", "all"]

  firefox-134:
    image: selenium/standalone-firefox:4.28.1-20250202
    container_name: firefox-134
    ports:
      - "4508:4444"
      - "7108:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2025", "all"]

  firefox-143:
    image: selenium/standalone-firefox:4.36.0-20251001
    container_name: firefox-143
    ports:
      - "4509:4444"
      - "7109:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["firefox", "2025", "all"]

  # ===================== EDGE =====================

  edge-96:
    image: selenium/standalone-edge:4.1.0-20211209
    container_name: edge-96
    ports:
      - "4601:4444"
      - "7201:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2021", "all"]

  edge-98:
    image: selenium/standalone-edge:4.1.2-20220217
    container_name: edge-98
    ports:
      - "4602:4444"
      - "7202:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2022", "all"]

  edge-108:
    image: selenium/standalone-edge:4.7.2-20221219
    container_name: edge-108
    ports:
      - "4603:4444"
      - "7203:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2022", "all"]

  edge-109:
    image: selenium/standalone-edge:4.8.0-20230131
    container_name: edge-109
    ports:
      - "4604:4444"
      - "7204:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2023", "all"]

  edge-119:
    image: selenium/standalone-edge:4.15.0-20231129
    container_name: edge-119
    ports:
      - "4605:4444"
      - "7205:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2023", "all"]

  edge-121:
    image: selenium/standalone-edge:4.17.0-20240123
    container_name: edge-121
    ports:
      - "4606:4444"
      - "7206:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2024", "all"]

  edge-130:
    image: selenium/standalone-edge:4.25.0-20241010
    container_name: edge-130
    ports:
      - "4607:4444"
      - "7207:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2024", "all"]

  edge-132:
    image: selenium/standalone-edge:4.28.1-20250202
    container_name: edge-132
    ports:
      - "4608:4444"
      - "7208:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2025", "all"]

  edge-140:
    image: selenium/standalone-edge:4.36.0-20251001
    container_name: edge-140
    ports:
      - "4609:4444"
      - "7209:7900"
    environment:
      - SE_VNC_NO_PASSWORD=1
      - SE_SCREEN_WIDTH=1920
      - SE_SCREEN_HEIGHT=1080
    shm_size: "2g"
    restart: unless-stopped
    profiles: ["edge", "2025", "all"]

INNEREOF

#-----------------------------------------------
# 6. Lab management script
#-----------------------------------------------
cat > /home/user/browser-lab/lab.sh << 'LABEOF'
#!/bin/bash
IP=$(hostname -I | awk '{print $1}')
LABDIR=~/browser-lab

case "$1" in
  start)
    PROFILE="${2:-all}"
    echo "Starting containers (profile: $PROFILE)..."
    cd "$LABDIR" && docker compose --profile "$PROFILE" up -d
    echo ""
    docker ps --format "table {{.Names}}\t{{.Ports}}" | grep -v "NAMES" | sort
    echo ""
    echo "Vervang localhost door $IP voor netwerktoegang."
    ;;
  stop)
    if [ -n "$2" ]; then
      cd "$LABDIR" && docker compose stop "$2"
    else
      cd "$LABDIR" && docker compose --profile all stop
    fi
    ;;
  urls)
    echo "--- Chrome ---"
    echo "  chrome-96 (2021) http://$IP:7001"
    echo "  chrome-98 (2022) http://$IP:7002"
    echo "  chrome-108 (2022) http://$IP:7003"
    echo "  chrome-109 (2023) http://$IP:7004"
    echo "  chrome-119 (2023) http://$IP:7005"
    echo "  chrome-121 (2024) http://$IP:7006"
    echo "  chrome-130 (2024) http://$IP:7007"
    echo "  chrome-132 (2025) http://$IP:7008"
    echo "  chrome-140 (2025) http://$IP:7009"
    echo "--- Firefox ---"
    echo "  firefox-95 (2021) http://$IP:7101"
    echo "  firefox-97 (2022) http://$IP:7102"
    echo "  firefox-107 (2022) http://$IP:7103"
    echo "  firefox-109 (2023) http://$IP:7104"
    echo "  firefox-120 (2023) http://$IP:7105"
    echo "  firefox-122 (2024) http://$IP:7106"
    echo "  firefox-131 (2024) http://$IP:7107"
    echo "  firefox-134 (2025) http://$IP:7108"
    echo "  firefox-143 (2025) http://$IP:7109"
    echo "--- Edge ---"
    echo "  edge-96 (2021) http://$IP:7201"
    echo "  edge-98 (2022) http://$IP:7202"
    echo "  edge-108 (2022) http://$IP:7203"
    echo "  edge-109 (2023) http://$IP:7204"
    echo "  edge-119 (2023) http://$IP:7205"
    echo "  edge-121 (2024) http://$IP:7206"
    echo "  edge-130 (2024) http://$IP:7207"
    echo "  edge-132 (2025) http://$IP:7208"
    echo "  edge-140 (2025) http://$IP:7209"
    echo ""
    echo "Wachtwoord: secret"
    ;;
  status)
    docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" 2>/dev/null
    echo ""
    free -h
    ;;
  playwright)
    BROWSER="${2:-chromium}"
    URL="${3:-http://localhost:3000}"
    cd ~/playwright-lab && PLAYWRIGHT_SKIP_VALIDATE_HOST_REQUIREMENTS=1 \
      npx playwright open --browser "$BROWSER" "$URL"
    ;;
  *)
    echo "Browser Test Lab"
    echo ""
    echo "  lab start [profile]   profiles: all, chrome, firefox, edge, 2021-2025"
    echo "  lab stop [naam]       Stop alles of één container"
    echo "  lab urls              Toon alle noVNC URLs"
    echo "  lab status            Systeem status"
    echo "  lab playwright [browser] [url]  Playwright (chromium/firefox)"
    ;;
esac
LABEOF

chmod +x /home/user/browser-lab/lab.sh

#-----------------------------------------------
# 7. Bash alias toevoegen
#-----------------------------------------------
echo 'alias lab="~/browser-lab/lab.sh"' >> /home/user/.bashrc

#-----------------------------------------------
# 8. First-boot script: Docker images pullen
#    Let op: 27 images, dit duurt 20-40 minuten
#-----------------------------------------------
cat > /etc/systemd/system/browserlab-firstboot.service << 'SERVICEEOF'
[Unit]
Description=Browser Lab — Pull Docker images on first boot
After=docker.service network-online.target
Wants=network-online.target
ConditionPathExists=!/home/user/.browserlab-installed

[Service]
Type=oneshot
User=root
# Pull per jaar om geheugengebruik te spreiden
ExecStart=/bin/bash -c '\
  echo "Pulling browser images... dit duurt 20-40 minuten." ; \
  cd /home/user/browser-lab && \
  docker compose --profile 2021 pull && \
  docker compose --profile 2022 pull && \
  docker compose --profile 2023 pull && \
  docker compose --profile 2024 pull && \
  docker compose --profile 2025 pull && \
  touch /home/user/.browserlab-installed && \
  echo "Browser Lab is klaar! Alle 27 images gedownload."'
RemainAfterExit=yes
TimeoutStartSec=3600

[Install]
WantedBy=multi-user.target
SERVICEEOF

systemctl enable browserlab-firstboot.service

#-----------------------------------------------
# 9. Playwright installeren
#    WebKit werkt NIET op Fedora 43 (Ubuntu-only)
#    Chromium en Firefox werken wel
#-----------------------------------------------
mkdir -p /home/user/playwright-lab
cd /home/user/playwright-lab
sudo -u user npm init -y
sudo -u user npm install playwright
# Zonder --with-deps (dat gebruikt apt-get, werkt niet op Fedora)
sudo -u user npx playwright install chromium firefox webkit

#-----------------------------------------------
# 10. Bestands-eigenaarschap fixen
#-----------------------------------------------
chown -R user:user /home/user/

echo "=== Browser Test Lab — Post-install voltooid ==="

%end

# Herstart na installatie
reboot
 
EOFKICKSTART
```

Voor Dual boot via de eerste Fedora browser lab toevoegen aan grub:  
```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
 
---
 
## Stap 2.2 — Kickstart bestand op USB zetten
 
### Optie A: Kickstart op dezelfde USB als de ISO
 
```bash
# 1. Maak een bootable Fedora USB (vervangt alles op de USB!)
sudo dd if=Fedora-Workstation-Live-x86_64-*.iso of=/dev/sdX bs=4M status=progress
sync
 
# 2. De USB heeft nu een partitie "Fedora-WS-Live"
#    Mount die partitie en kopieer het kickstart bestand erbij
sudo mount /dev/sdX1 /mnt
sudo cp kickstart.cfg /mnt/
sudo umount /mnt
```
 
### Optie B: Kickstart op een tweede USB-stick
 
```bash
# Formatteer een kleine USB als FAT32
sudo mkfs.vfat /dev/sdY1
sudo mount /dev/sdY1 /mnt
sudo cp kickstart.cfg /mnt/
sudo umount /mnt
```
 
### Optie C: Kickstart via je netwerk
 
```bash
# Serveer het bestand via een simpele HTTP server op je werkcomputer
cd /pad/naar/kickstart/
python3 -m http.server 8080
# Het bestand is nu beschikbaar op http://jouw-ip:8080/kickstart.cfg
```
 
---
 
## Stap 2.3 — Installatie starten met Kickstart
 
### Booten en Kickstart activeren
 
1. Boot de doelmachine vanaf de Fedora USB
2. In het GRUB bootmenu: selecteer "Install Fedora" maar druk **NIET op Enter**
3. Druk op **Tab** (BIOS) of **e** (UEFI) om de boot parameters te bewerken
4. Voeg aan het einde van de `linux` of `linuxefi` regel toe:
```
# Als kickstart op dezelfde ventoy USB staat:
inst.ks=hd:LABEL=Ventoy:/kickstart.cfg

# Als kickstart op dezelfde USB staat:
inst.ks=hd:LABEL=Fedora-WS-Live:/kickstart.cfg
 
# Als kickstart op een tweede USB staat:
inst.ks=hd:/dev/sdb1:/kickstart.cfg
 
# Als kickstart via je netwerk wordt geserveerd:
inst.ks=http://192.168.1.50:8080/kickstart.cfg
```
 
5. Druk op **Enter** (BIOS) of **Ctrl+X** (UEFI) om te booten  

**Alternatief:** als je een `/ventoy/ventoy.json` op de USB hebt aangemaakt,
hoef je stap 2-5 niet te doen — de parameter wordt automatisch meegegeven:
```
{
    "boot_params": [
        {
            "image": "/Fedora-Workstation-Live-x86_64-43-1.1.iso",
            "param": "inst.ks=hd:LABEL=Ventoy:/kickstart.cfg"
        }
    ]
}
```
6. De installatie draait nu volledig automatisch
7. Na ~15-20 minuten herstart de machine
8. Bij eerste boot trekt het firstboot-script automatisch alle 27 Docker images binnen (~20-40 min)
---
 
## Stap 2.4 — Na installatie verifiëren
 
```bash
# Log in als user (wachtwoord: browserlab)
 
# Check of het firstboot script klaar is
systemctl status browserlab-firstboot.service
 
# Als het nog draait, bekijk de voortgang
journalctl -u browserlab-firstboot -f
 
# Als het klaar is: test
lab start 2024
lab status
lab urls
 
# Open in je browser (vervang IP)
# http://<machine-ip>:7006 → Chrome 121
# http://<machine-ip>:7106 → Firefox 122
# http://<machine-ip>:7206 → Edge 121
 
# Alles stoppen
lab stop
```
 
---
 
## Stap 2.5 — Kickstart bestand delen
 
### Wat je deelt
 
1. Het `kickstart.cfg` bestand (klein tekstbestand)
2. Een link naar de Fedora 43 ISO download
3. De installatie-instructies hieronder
### README voor collega's
 
```markdown
# Browser Test Lab — Installatie
 
## Wat je nodig hebt
- Een computer (of VM) met minstens 8 GB RAM en 80 GB vrije schijfruimte
- Een USB-stick van minstens 4 GB
 
## Stappen
1. Download Fedora Workstation 43: https://fedoraproject.org/workstation/download
2. Brand de ISO naar een USB-stick (met Balena Etcher of dd)
3. Kopieer `kickstart.cfg` naar de USB-stick
4. Boot van de USB, druk Tab/e in het bootmenu
5. Voeg toe: `inst.ks=hd:LABEL=Fedora-WS-Live:/kickstart.cfg`
6. Wacht ~20 minuten voor de installatie
7. Na herstart: wacht nog ~20-40 minuten terwijl Docker images worden gedownload
8. Log in met gebruiker `user`, wachtwoord `browserlab`
9. Wijzig je wachtwoord: `passwd`
10. Type `lab start 2024` om browsers uit 2024 te starten
 
## Browsers openen
Open in je browser: http://<machine-ip>:<poort>
Type `lab urls` voor een overzicht van alle URLs.
 
## Profielen
Je hoeft niet alle 27 containers tegelijk te draaien (max ~3-4 met 4 GB RAM).
Gebruik profielen:
- `lab start chrome`    — alle 9 Chrome versies
- `lab start firefox`   — alle 9 Firefox versies
- `lab start edge`      — alle 9 Edge versies
- `lab start 2024`      — alle browsers uit 2024
- `lab start all`       — alles (alleen als je genoeg RAM hebt)
 
## Poorten
| Poort range | Browser |
|-------------|---------|
| 7001-7009   | Chrome  |
| 7101-7109   | Firefox |
| 7201-7209   | Edge    |
```
 
---
 
## Probleemoplossing
 
### Docker images pullen mislukt bij firstboot
 
```bash
# Handmatig opnieuw proberen (per jaar om timeouts te vermijden)
cd ~/browser-lab
docker compose --profile 2021 pull
docker compose --profile 2022 pull
docker compose --profile 2023 pull
docker compose --profile 2024 pull
docker compose --profile 2025 pull
touch ~/.browserlab-installed
```
 
### KVM werkt niet (geen /dev/kvm)
 
```bash
# Check of je CPU virtualisatie ondersteunt
egrep -c '(vmx|svm)' /proc/cpuinfo
# Moet > 0 zijn
 
# Op een VM: check of nested virtualization aan staat
cat /sys/module/kvm_intel/parameters/nested
# Moet "Y" zijn
```
 
### noVNC is niet bereikbaar vanaf een andere computer
 
```bash
# Firewall check
sudo firewall-cmd --list-ports
# Moet de juiste poortranges bevatten
 
# Docker luistert op alle interfaces?
docker port chrome-121
# Moet "0.0.0.0:7006->7900/tcp" tonen
```
 
### Te weinig RAM
 
```bash
# Draai één jaarprofiel tegelijk
lab start 2024
# In plaats van alles
 
# Of start individuele containers
docker compose --profile chrome up -d chrome-130
 
# Check swap
swapon --show
```
 
### dnf config-manager fout op Fedora 43
 
```bash
# Fedora 43 gebruikt dnf5 — de juiste syntax is:
dnf config-manager addrepo --from-repofile=URL
# NIET: dnf config-manager --add-repo URL
```
 
### Playwright WebKit fout
 
```bash
# WebKit werkt niet op Fedora 43 (Ubuntu-only libraries)
# Gebruik Chromium of Firefox via Playwright:
lab playwright chromium http://example.com
lab playwright firefox http://example.com
# Voor WebKit/Safari testen: gebruik de Docker containers
```
 
---
 
## Overzicht browser versies
 
| Jaar | Chrome    | Firefox    | Edge      |
|------|-----------|------------|-----------|
| 2021 | 96        | 95         | 96        |
| 2022 | 98, 108   | 97, 107    | 98, 108   |
| 2023 | 109, 119  | 109, 120   | 109, 119  |
| 2024 | 121, 130  | 122, 131   | 121, 130  |
| 2025 | 132, 140  | 134, 143   | 132, 140  |
 
---
 
## Samenvatting bestanden om te delen
 
| Bestand            | Grootte  | Doel                                        |
|--------------------|----------|---------------------------------------------|
| kickstart.cfg      | ~8 KB    | Automatische installatie + configuratie      |
| Fedora 43 ISO      | ~2 GB    | Standaard Fedora installer (niet aangepast)  |
| README.md          | ~2 KB    | Installatie-instructies voor collega's        |
 
Totaal te delen: **~2 GB** (waarvan 99.9% de standaard Fedora ISO is).
De 27 Docker images (~20-25 GB) worden automatisch gedownload bij eerste boot.
