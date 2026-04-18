# Fase 1: Browser Testing Lab — VMware localhost + networkhost
 
Fedora 43 VM in VMware met Chrome, Firefox en Edge (2021–2025).
Toegang via noVNC in je browser. Getest en werkend op april 2026.
 
---
 
## Vereisten
 
- VMware Workstation (Windows/Linux) of VMware Fusion (macOS)
- Minstens 8 GB RAM op de host
- 80 GB vrije schijfruimte
- Fedora Workstation ISO: https://fedoraproject.org/workstation/download
---
 
## Stap 1 — VM aanmaken in VMware
 
### VM-instellingen
 
| Instelling        | Waarde                                |
|-------------------|---------------------------------------|
| Naam              | BrowserTestLab                        |
| Guest OS          | Linux → Fedora 64-bit                 |
| RAM               | 4096 MB (of meer als beschikbaar)     |
| CPU               | 4 cores (max helft van je host)       |
| Harde schijf      | 80 GB                                 |
| Disk type         | **Store as single file** (niet split) |
| Netwerk           | NAT                                   |
| CD/DVD            | Wijs naar de Fedora ISO               |
 
### Nested Virtualization aanzetten
 
Dit is nodig voor KVM binnen de VM.
 
1. Klik op **Processors** in de VM settings
2. Vink aan: **Virtualize Intel VT-x/EPT or AMD-V/RVI**
---
 
## Stap 2 — Fedora installeren
 
1. Start de VM, boot van de ISO
2. Kies "Install to Hard Drive"
3. Taal: **Engels**
4. Storage configuration: **Encrypt my data → NEE** (niet aanvinken)
5. Third-Party Repositories: **Enable Third-Party Repositories** → klik erop
6. Maak een gebruiker aan:
   - Gebruikersnaam: `user`
   - Wachtwoord: kies iets simpels
   - Vink "Administrator" aan
7. Klik "Begin Installation"
8. Na installatie: herstart, verwijder de ISO uit de virtuele CD drive
---
 
## Stap 3 — Basissysteem configureren
 
### Systeem updaten
 
```bash
sudo dnf upgrade -y
sudo reboot
```
 
### VMware Tools installeren
 
```bash
sudo dnf install -y open-vm-tools open-vm-tools-desktop
sudo systemctl enable --now vmtoolsd
```
 
### Automatische updates uitzetten
 
```bash
# dnf-automatic bestaat niet op Fedora 43, deze stap overslaan
# dnf-automatic-install timer masken voor de zekerheid
sudo systemctl mask dnf-automatic-install.timer
 
# GNOME Software updates uitzetten
gsettings set org.gnome.software download-updates false
gsettings set org.gnome.software allow-updates false
 
# PackageKit uitzetten
sudo systemctl disable --now packagekit
sudo systemctl mask packagekit
```
 
### Essentiële tools installeren
 
```bash
sudo dnf install -y \
  git curl wget htop tmux vim net-tools \
  firewall-config \
  python3 python3-pip \
  nodejs npm
```
 
### Swap file aanmaken
 
```bash
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```
 
---
 
## Stap 4 — Docker installeren
 
Fedora 43 gebruikt `dnf5` — de syntax voor repo toevoegen is anders dan in oudere tutorials.
 
```bash
# Docker repo toevoegen (dnf5 syntax)
sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
 
# Docker installeren
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
 
# Starten en inschakelen
sudo systemctl enable --now docker
 
# Gebruiker toevoegen aan docker groep
sudo usermod -aG docker user
newgrp docker
```
 
Test of Docker werkt (in de nieuwe shell na `newgrp`):
 
```bash
docker run hello-world
```
 
---
 
## Stap 5 — Browser containers opzetten
 
### Mapstructuur
 
```bash
mkdir -p ~/browser-lab
cd ~/browser-lab
```
 
### docker-compose.yml aanmaken
 
Dit bestand bevat Chrome, Firefox en Edge — eerste en laatste versie per jaar van 2021 tot 2025.
Opera is niet beschikbaar (Selenium image deprecated sinds 2021).
Vroeg 2021 (Chrome 88) valt vóór Selenium 4 en is niet beschikbaar met noVNC.
 
```bash
cat > ~/browser-lab/docker-compose.yml << 'EOFCOMPOSE'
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
 
EOFCOMPOSE
```
 
### Docker images downloaden
 
Start nooit alle 30 containers tegelijk — met 4 GB RAM kun je ~3-4 tegelijk draaien.
 
```bash
cd ~/browser-lab
docker compose --profile all pull
```
 
Als de pull vastloopt (TLS timeout), druk Ctrl+C en probeer opnieuw.
Je kunt ook per jaar pullen:
 
```bash
docker compose --profile 2023 pull
docker compose --profile 2024 pull
```
 
### Docker images lokaal opslaan (optioneel)
 
Alleen nodig als je later een offline ISO wilt bouwen.
 
```bash
mkdir -p ~/browser-lab/images
 
cd ~/browser-lab
for image in $(docker compose --profile all config --images); do
  filename=$(echo "$image" | tr '/:' '-').tar.gz
  echo "Opslaan: $image → $filename"
  docker save "$image" | gzip > ~/browser-lab/images/"$filename"
done
 
echo "Totale grootte:"
du -sh ~/browser-lab/images/
```
 
---
 
## Stap 6 — KVM/QEMU installeren (voor Safari VMs)
 
```bash
sudo dnf install -y \
  qemu-kvm libvirt virt-manager virt-install \
  bridge-utils edk2-ovmf swtpm swtpm-tools
 
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt user
newgrp libvirt
 
# Check of KVM werkt
ls /dev/kvm
# Moet "/dev/kvm" tonen zonder fout
```
 
---
 
## Stap 7 — Playwright installeren
 
Playwright WebKit werkt NIET op Fedora 43 (Ubuntu-only libraries).
Chromium en Firefox werken wel.
 
```bash
cd ~
mkdir playwright-lab && cd playwright-lab
npm init -y
npm install playwright
 
# Browsers installeren (zonder --with-deps, dat gebruikt apt-get)
npx playwright install chromium firefox webkit
 
# Dependencies handmatig installeren
sudo dnf install -y alsa-lib atk at-spi2-atk cups-libs libdrm mesa-libgbm \
  pango cairo libxkbcommon libXcomposite libXdamage libXfixes libXrandr \
  libwayland-client libwayland-server nss nspr gtk3 libXt \
  enchant2 libsecret hyphen harfbuzz-icu libmanette \
  gstreamer1-plugins-good gstreamer1-plugins-base woff2 \
  gstreamer1-libav gstreamer1-plugins-bad-free
```
 
Chromium en Firefox testen:
 
```bash
PLAYWRIGHT_SKIP_VALIDATE_HOST_REQUIREMENTS=1 npx playwright open --browser chromium https://example.com
PLAYWRIGHT_SKIP_VALIDATE_HOST_REQUIREMENTS=1 npx playwright open --browser firefox https://example.com
```
 
WebKit geeft fouten over ontbrekende libraries (`libicudata.so.74`, `libjpeg.so.8`).
Dit is een bekend probleem — Playwright WebKit is gecompileerd voor Ubuntu.
Gebruik de Docker containers voor Safari/WebKit testen.
 
---
 
## Stap 8 — Lab management script
 
```bash
cat > ~/browser-lab/lab.sh << 'LABEOF'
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
 
chmod +x ~/browser-lab/lab.sh
echo 'alias lab="~/browser-lab/lab.sh"' >> ~/.bashrc
source ~/.bashrc
```
 
---
 
## Stap 9 — Firewall configureren
 
```bash
sudo firewall-cmd --permanent --add-port=7001-7009/tcp
sudo firewall-cmd --permanent --add-port=7101-7109/tcp
sudo firewall-cmd --permanent --add-port=7201-7209/tcp
sudo firewall-cmd --permanent --add-port=4401-4409/tcp
sudo firewall-cmd --permanent --add-port=4501-4509/tcp
sudo firewall-cmd --permanent --add-port=4601-4609/tcp
sudo firewall-cmd --reload
 
sudo firewall-cmd --list-ports
```
 
---
 
## Stap 10 — Testen
 
```bash
# Containers starten (bijv. 2024)
lab start 2024
 
# Check status
lab status
 
# Bekijk URLs
lab urls
 
# Open in je browser
# http://localhost:7006 → Chrome 121
# http://localhost:7106 → Firefox 122
# http://localhost:7206 → Edge 121
# noVNC wachtwoord: secret
 
# Voor fullscreen: voeg toe aan de URL
# http://localhost:7006/?autoconnect=1&resize=scale
 
# Alles stoppen
lab stop
```
 
---
 
## Stap 11 — Snapshot maken
 
Voordat je verdergaat:
 
```bash
lab stop
sudo poweroff
```
 
Maak een snapshot in VMware: VM → Snapshot → Take Snapshot.
Noem het "browser-lab-compleet".
 
---
 
## Overzicht browser versies
 
| Jaar | Chrome    | Firefox    | Edge      |
|------|-----------|------------|-----------|
| 2021 | 96        | 95         | 96        |
| 2022 | 98, 108   | 97, 107    | 98, 108   |
| 2023 | 109, 119  | 109, 120   | 109, 119  |
| 2024 | 121, 130  | 122, 131   | 121, 130  |
| 2025 | 132, 140  | 134, 143   | 132, 140  |
 
Browserversies zijn benaderingen op basis van de Selenium release datum.
 
## noVNC poorten
 
| Poort range | Browser |
|-------------|---------|
| 7001-7009   | Chrome  |
| 7101-7109   | Firefox |
| 7201-7209   | Edge    |
 
## Bekende problemen
 
- **Opera**: niet beschikbaar als Selenium Docker image (deprecated sinds 2021)
- **Vroeg 2021**: Chrome 88, Firefox 85 vallen vóór Selenium 4, niet beschikbaar met noVNC
- **Playwright WebKit**: werkt niet op Fedora 43 (Ubuntu-only libraries). Gebruik Chromium/Firefox via Playwright, of de Docker containers voor visueel testen
- **Fedora 43 dnf5**: Docker repo toevoegen met `dnf config-manager addrepo --from-repofile=URL` (niet `--add-repo`)
- **noVNC wachtwoord**: `SE_VNC_NO_PASSWORD=1` werkt niet bij oudere Selenium images. Wachtwoord is altijd `secret`
- **RAM**: met 4 GB kun je ~3-4 containers tegelijk draaien, niet alle 27