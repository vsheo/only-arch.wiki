# Browser Testing Lab — Setup Guide
 
> Fedora 43 VM met Chrome, Firefox en Edge (2021–2025).
Toegang via noVNC in je browser.
 
---
 
## Stap 1 — Docker installeren
 
```bash
# Docker repo toevoegen (Fedora 43 / dnf5 syntax)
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
 
## Stap 2 — Mapstructuur aanmaken
 
```bash
mkdir -p ~/browser-lab
cd ~/browser-lab
```
 
---
 
## Stap 3 — docker-compose.yml aanmaken
 
```bash
cat > ~/browser-lab/docker-compose.yml << 'EOF'
# ============================================================
# Browser Testing Lab — 2021-2025 Coverage
# Chrome, Firefox, Edge — eerste en laatste versie per jaar
# ============================================================
#
# BELANGRIJK:
# - Dit zijn 30 containers, start er NOOIT alle tegelijk!
#   Met 4GB RAM kun je ~3-4 tegelijk draaien.
# - Gebruik: docker compose up chrome-96 firefox-95 edge-96
# - Opera is NIET beschikbaar (Selenium image deprecated sinds 2021)
# - Vroeg 2021 (Chrome 88) valt vóór Selenium 4, daarom
#   beginnen we bij eind 2021 (Chrome 96).
#
# noVNC poorten:
#   Chrome:  7001-7010
#   Firefox: 7101-7110
#   Edge:    7201-7210
# ============================================================
 
services:
 
  # ===================== CHROME =====================
 
  # --- 2021 (eind) ---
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
 
  # --- 2022 ---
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
 
  # --- 2023 ---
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
 
  # --- 2024 ---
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
 
  # --- 2025 ---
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
 
  # --- 2021 (eind) ---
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
 
  # --- 2022 ---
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
 
  # --- 2023 ---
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
 
  # --- 2024 ---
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
 
  # --- 2025 ---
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
 
  # --- 2021 (eind) ---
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
 
  # --- 2022 ---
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
 
  # --- 2023 ---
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
 
  # --- 2024 ---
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
 
  # --- 2025 ---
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
EOF
```
 
---
 
## Stap 4 — Docker images downloaden
 
Pull alle images. Dit duurt lang (~30-60 min afhankelijk van internetsnelheid).
 
```bash
cd ~/browser-lab
docker compose --profile all pull
```
 
Als de pull vastloopt (TLS timeout), druk Ctrl+C en probeer opnieuw — al gedownloade layers worden overgeslagen. Je kunt ook per jaar pullen:
 
```bash
docker compose --profile 2021 pull
docker compose --profile 2022 pull
docker compose --profile 2023 pull
docker compose --profile 2024 pull
docker compose --profile 2025 pull
```
 
---
 
## Stap 5 — Containers starten
 
Start nooit alle 30 tegelijk. Met 4 GB RAM kun je ~3-4 containers tegelijk draaien.
 
```bash
cd ~/browser-lab
 
# Per browser (alle versies van één browser)
docker compose --profile chrome up -d
 
# Per jaar (Chrome + Firefox + Edge van dat jaar)
docker compose --profile 2024 up -d
 
# Individuele containers
docker compose up chrome-130 firefox-131 edge-130 -d
```
 
---
 
## Stap 6 — Browsers openen via noVNC
 
Open je webbrowser in de VM (of op een andere computer op het netwerk) en ga naar:

http://localhost:4401  
> selium grid overview

browser vinbden, op de selium grid pagina:  
`Rechter klik → Applications → Network`  

 
| Container   | noVNC URL                        |
|-------------|----------------------------------|
| chrome-96   | http://localhost:7001            |
| chrome-98   | http://localhost:7002            |
| chrome-108  | http://localhost:7003            |
| chrome-109  | http://localhost:7004            |
| chrome-119  | http://localhost:7005            |
| chrome-121  | http://localhost:7006            |
| chrome-130  | http://localhost:7007            |
| chrome-132  | http://localhost:7008            |
| chrome-140  | http://localhost:7009            |
| firefox-95  | http://localhost:7101            |
| firefox-97  | http://localhost:7102            |
| firefox-107 | http://localhost:7103            |
| firefox-109 | http://localhost:7104            |
| firefox-120 | http://localhost:7105            |
| firefox-122 | http://localhost:7106            |
| firefox-131 | http://localhost:7107            |
| firefox-134 | http://localhost:7108            |
| firefox-143 | http://localhost:7109            |
| edge-96     | http://localhost:7201            |
| edge-98     | http://localhost:7202            |
| edge-108    | http://localhost:7203            |
| edge-109    | http://localhost:7204            |
| edge-119    | http://localhost:7205            |
| edge-121    | http://localhost:7206            |
| edge-130    | http://localhost:7207            |
| edge-132    | http://localhost:7208            |
| edge-140    | http://localhost:7209            |
 
Vanaf een andere computer op je netwerk: vervang `localhost` door het IP-adres van de VM (`hostname -I`).
 
---
 
## Stap 7 — Containers stoppen
 
```bash
cd ~/browser-lab
 
# Alles stoppen
docker compose --profile all stop
 
# Specifiek profiel stoppen
docker compose --profile 2024 stop
 
# Individueel
docker compose stop chrome-130
```
 
---
 
## Stap 8 — Status bekijken
 
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
 
---
 
## Overzicht browser versies
 
| Jaar | Chrome      | Firefox      | Edge        |
|------|-------------|--------------|-------------|
| 2021 | 96 (eind)   | 95 (eind)    | 96 (eind)   |
| 2022 | 98, 108     | 97, 107      | 98, 108     |
| 2023 | 109, 119    | 109, 120     | 109, 119    |
| 2024 | 121, 130    | 122, 131     | 121, 130    |
| 2025 | 132, 140    | 134, 143     | 132, 140    |
 
Browserversies zijn benaderingen — de exacte versie hangt af van wat Selenium op die datum bundelde.
 
---
 
## Opmerkingen
- **Vroeg 2021** (Chrome 88, Firefox 85) valt vóór Selenium 4 en is niet beschikbaar met noVNC. We beginnen bij eind 2021.
- **Fedora 43** gebruikt `dnf5`. De Docker repo syntax is `dnf config-manager addrepo --from-repofile=URL` (niet `--add-repo`).
- Als een image tag niet werkt, check de beschikbare tags op https://hub.docker.com/r/selenium/standalone-chrome/tags