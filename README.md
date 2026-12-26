# 🏠 My Homelab Docker Setup

[![Docker-CI](https://github.com/Leschock-Syu/homelab-docker/actions/workflows/lint.yml/badge.svg)](https://github.com/Leschock-Syu/homelab-docker/actions/workflows/lint.yml)

[🇷🇺 Русская версия](README.ru.md)

My self-hosted homelab infrastructure built with Docker Compose. It includes reverse proxy routing, torrent downloading, obfuscated VPN, network file storage, local ad-blocking DNS, and a full monitoring stack.

---

## 🗺 Service Map & Routing

The entire lab operates behind a single entry point (**Nginx Proxy Manager**) and a local DNS server (**AdGuard Home**). Clean, secure domains are used instead of raw IP addresses and ports.

### 🌐 Networking & Management

| Service | Purpose | Internal Access | Notes |
| :--- | :--- | :--- | :--- |
| **Nginx Proxy Manager** | Reverse proxy and SSL certificate management | `http://<SERVER_IP>:81` | Routes traffic across containers |
| **AdGuard Home** | Local DNS (Split-DNS) and network-wide ad blocker | `http://<SERVER_IP>:8085` | Port `53/udp` serves DNS to the local network |
| **DuckDNS** | Dynamic DNS client | Runs in background | Keeps external IP updated for your domain |

### 🛠 Core Services

| Service | Purpose | Access / Link | Configs / Notes |
| :--- | :--- | :--- | :--- |
| **qBittorrent** | Torrent client | `https://qbit.YOUR_DOMAIN` | Check container logs for temporary password on first launch |
| **AmneziaWG Easy** | Personal obfuscated VPN (WireGuard) | `https://vpn.YOUR_DOMAIN` | Client configs and QR codes are generated in the web UI |
| **Samba (SMB)** | Network shared folders for PC/TV | `smb://<SERVER_IP>` | Local network file shares (exposed directly) |

### 📊 Monitoring Stack (`/monitoring` directory)

| Service | Purpose | Access / Link |
| :--- | :--- | :--- |
| **Grafana** | Visualization dashboards and graphs | `https://grafana.YOUR_DOMAIN` |
| **Prometheus** | Metrics scraper and time-series database | `https://prometheus.YOUR_DOMAIN` |
| **cAdvisor** | Docker container resource analytics | Internal port `8081` |
| **Node Exporter** | Host hardware metrics (CPU, RAM, Disk) | Internal port `9100` |
| **Uptime Kuma** | Status monitoring and alerts (Ntfy/Telegram) | `https://kuma.YOUR_DOMAIN` |

---

## 🚀 Deployment From Scratch

> **Tip:** You can automate the entire server setup and deployment using my companion Ansible playbook: [homelab-ansible-deploy](https://github.com/Leschock-Syu/homelab-ansible-deploy).

### Step 1. System Preparation (Important!)
Before starting the containers, ensure port `53` is free so AdGuard Home can act as your local DNS server, and add your user to the `docker` group to avoid running Compose with `sudo` (which would create volumes under `/root`).

```bash
# 1. Add your user to the docker group (requires re-login to take effect)
sudo usermod -aG docker \$USER

# 2. Verify that port 53 is free:
ss -tulpn | grep :53

# The output should be empty. If it's busy, it's likely occupied by systemd-resolved (on clean Debian 12.7 it is free by default).
```

### Step 2. Shared Virtual Network
Create an external Docker network so containers across both Compose files can communicate:

```bash
docker network create homelab_net
# You can choose any name as long as it matches the networks block in the Compose files.
```

### Step 3. Launch the Stack
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Leschock-Syu/homelab-docker
   cd homelab-docker
   ```
2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   nano .env
   ```
3. **Start all services** (the root `docker-compose.yml` uses `include` to launch the monitoring stack simultaneously):
   ```bash
   docker compose up -d
   ```

---

## 🔧 Management Cheatsheet

**Common container commands:**
```bash
# Stop the entire stack
docker compose down

# Restart a single unresponsive container
docker compose restart qbittorrent

# Follow live logs for a specific service
docker compose logs -f amneziawg-easy

# Check real-time container resource usage
docker stats
```

---

## 🔔 Setting Up Notifications in Uptime Kuma

For reliable push alerts when a service goes down, **Ntfy** is the easiest option:

1. Install the Ntfy mobile app and subscribe to a unique topic name.
2. In Uptime Kuma, open **Settings** (top-right corner) -> **Notifications** -> **Setup Notification**.
3. **Notification Type:** `Ntfy`.
4. **Ntfy Server URL:** `https://ntfy.sh<your_topic_name>`.
5. Click **Test** — you should receive a push notification on your phone.

### Adding Services to Monitoring (New Monitor)
With local Split-DNS active, services can be monitored directly via their domain names:

**For web services (e.g., Grafana):**
- **Monitor Type:** `HTTP(s)`
- **Friendly Name:** `Grafana`
- **URL:** `https://<your_service_domain>`

**For non-HTTP services (e.g., Samba):**
- **Monitor Type:** `TCP Port`
- **Friendly Name:** `Samba`
- **Hostname:** `<SERVER_IP>` (your server's local IP)
- **Port:** `445`
