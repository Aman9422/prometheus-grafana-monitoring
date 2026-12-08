# Prometheus + Grafana Server Monitoring Lab

A local monitoring stack run with Docker Compose: **Node Exporter** exposes system metrics, **Prometheus** scrapes them and evaluates alert rules, and **Grafana** shows them on a dashboard that is provisioned from code.

![Dashboard](docs/screenshots/dashboard.png)

## Architecture

```mermaid
flowchart LR
  U["Browser<br/>(localhost only)"]
  subgraph host["Windows 11 laptop - Docker Desktop (WSL2 VM)"]
    subgraph net["Compose network: monitoring"]
      NE["Node Exporter<br/>:9100"]
      P["Prometheus :9090<br/>+ alert rules"]
      G["Grafana :3000<br/>provisioned data source + dashboard"]
    end
  end
  P -- "scrapes /metrics every 15s" --> NE
  G -- "PromQL queries" --> P
  U --> G
  U --> P
```

- **Node Exporter** exposes CPU, memory, disk, and network metrics at `/metrics`.
- **Prometheus** pulls ("scrapes") those metrics every 15 seconds, stores them as time series, and evaluates the alert rules.
- **Grafana** runs PromQL queries against Prometheus to draw the dashboard.
- All ports are published on `127.0.0.1` only, so other devices on the network cannot reach them.

## Tech stack

| Component | Version |
|---|---|
| Prometheus | v3.5.0 |
| Node Exporter | v1.9.1 |
| Grafana | 12.1.0 |
| Docker Compose | v2+ (Docker Desktop, WSL2 backend) |

## Quick start

```bash
git clone <your-repo-url>
cd prometheus-grafana-monitoring
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
# edit .env and set GRAFANA_ADMIN_PASSWORD (avoid the $ character)
docker compose up -d
docker compose ps
```

| Service | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 (user `admin`, password from `.env`) |
| Node Exporter | http://localhost:9100/metrics |

Grafana loads the Prometheus data source and the **Node Overview** dashboard automatically from `grafana/provisioning/` and `grafana/dashboards/`.

## What is actually being monitored

This lab runs on Docker Desktop for Windows, so the numbers describe the **Docker Desktop WSL2 virtual machine**, not Windows itself:

- **CPU and memory** are those of the WSL2 VM.
- **Network** panel shows only the Node Exporter container's own `eth0` interface, because the exporter does not use host networking. It is mostly Prometheus scrape traffic and is not a measure of laptop network use.
- **Disk** panel shows two filesystems: the Docker data disk (`/mnt/docker-desktop-disk`) and the Windows `C:` drive (`/mnt/host/c`, mounted into the VM over 9p).
- Alerts are evaluated by Prometheus and visible at http://localhost:9090/alerts. **Alertmanager is not configured**, so no notifications are sent.