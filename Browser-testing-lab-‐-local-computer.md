# Browser Test Lab — Linux Laptop Setup
 
Chrome, Firefox en Edge (2021–2025) via Docker containers.
Toegang via noVNC in je browser. Werkt op Fedora, Ubuntu, Debian en andere Linux distro's.
 
---
 
## Stap 1 — Docker installeren
 
### Fedora (38+)
 
```bash
sudo dnf -y install dnf-plugins-core
 
# Fedora 43+ (dnf5):
sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
 
# Fedora 42 en ouder (dnf4):
# sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
 
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
 
### Ubuntu / Debian
 
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
 
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
 
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
 
### Docker starten en gebruiker toevoegen
 
```bash
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```
 
Test (in de nieuwe shell na `newgrp`):
 
```bash
docker run hello-world
```
 
---
 
## Stap 2 — Browser lab opzetten
 
```bash
mkdir -p ~/browser-lab
cd ~/browser-lab
```
 
### docker-compose.yml aanmaken
 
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
 
---
 
## Stap 3 — Lab management script installeren
 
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
  *)
    echo "Browser Test Lab"
    echo ""
    echo "  lab start [profile]   profiles: all, chrome, firefox, edge, 2021-2025"
    echo "  lab stop [naam]       Stop alles of één container"
    echo "  lab urls              Toon alle noVNC URLs"
    echo "  lab status            Systeem status"
    ;;
esac
LABEOF
 
chmod +x ~/browser-lab/lab.sh
 
# Alias toevoegen (werkt voor bash en zsh)
SHELL_RC="$HOME/.bashrc"
[ -f "$HOME/.zshrc" ] && SHELL_RC="$HOME/.zshrc"
grep -q 'alias lab=' "$SHELL_RC" 2>/dev/null || echo 'alias lab="~/browser-lab/lab.sh"' >> "$SHELL_RC"
source "$SHELL_RC"
```
 
---
 
## Stap 4 — Docker images downloaden
 
Dit duurt ~30-60 minuten. Je kunt per jaar pullen om het beheersbaarder te houden.
 
```bash
cd ~/browser-lab
 
# Alles in één keer
docker compose --profile all pull
 
# Of per jaar (bij trage verbinding)
docker compose --profile 2021 pull
docker compose --profile 2022 pull
docker compose --profile 2023 pull
docker compose --profile 2024 pull
docker compose --profile 2025 pull
```
 
Als het vastloopt (TLS timeout): Ctrl+C en opnieuw. Al gedownloade layers worden overgeslagen.
 
---
 
## Stap 5 — Testen
 
```bash
# Start browsers van 2024
lab start 2024
 
# Bekijk URLs
lab urls
 
# Open in je browser:
# http://localhost:7006 → Chrome 121
# http://localhost:7106 → Firefox 122
# http://localhost:7206 → Edge 121
 
# noVNC wachtwoord: secret
# Voor fullscreen: http://localhost:7006/?autoconnect=1&resize=scale
 
# In het noVNC-scherm: rechtermuisklik → Applications → Network → browser openen
 
# Status bekijken
lab status
 
# Alles stoppen
lab stop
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
 
## noVNC poorten
 
| Poort range | Browser |
|-------------|---------|
| 7001-7009   | Chrome  |
| 7101-7109   | Firefox |
| 7201-7209   | Edge    |
 
## Bekende problemen
 
- **Opera**: niet beschikbaar als Selenium Docker image (deprecated sinds 2021)
- **Vroeg 2021**: Chrome 88, Firefox 85 vallen vóór Selenium 4, niet beschikbaar met noVNC
- **noVNC wachtwoord**: altijd `secret` (ook bij oudere images)
- **RAM**: met 8 GB kun je ~6-8 containers tegelijk, met 16 GB alles
- **Fedora 43+ dnf5**: gebruik `dnf config-manager addrepo --from-repofile=URL`
- Als een image tag niet werkt: check https://hub.docker.com/r/selenium/standalone-chrome/tags