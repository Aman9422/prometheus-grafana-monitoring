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
git clone https://github.com/Aman9422/prometheus-grafana-monitoring.git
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


## Dashboard

| Panel | What it shows |
|---|---|
| CPU utilization | Average CPU use across all cores of the WSL2 VM |
| Memory utilization | `1 - MemAvailable / MemTotal` |
| Disk usage | Docker data disk and Windows `C:` drive |
| Network traffic (exporter container, eth0) | Receive and transmit rate of the exporter container only |
| Node Exporter status | `up` metric mapped to UP / DOWN |

![CPU panel during two load tests](docs/screenshots/dashboard-cpu-load.png)

## Alert rules

Rules live in `prometheus/alert_rules.yml`. Prometheus evaluates them, and firing alerts appear at http://localhost:9090/alerts.

| Alert | Condition | For | How it was verified |
|---|---|---|---|
| NodeExporterDown | `up{job="node"} == 0` | 1m | **Live:** stopped the exporter container. Went pending, then firing, and cleared after restart. |
| HighCpuUtilization | average CPU > 80% (1m rate) | 1m | **Live:** 16 busy loops for 5 minutes, peak 99.8%. Fired in two separate runs. |
| HighMemoryUtilization | memory > 85% | 5m | **Unit test only.** Expression also checked on real data (about 11%). |
| DiskUsageHigh | `/mnt/host/c` or `/mnt/docker-desktop-disk` > 90% | 5m | **Unit test only.** Expression also checked on real data (C: 87.2%, Docker disk 5.5%). |

The CPU rule uses a short window and `for: 1m` so it can be demonstrated quickly. Production rules would use longer windows.

![NodeExporterDown firing](docs/screenshots/alert-firing.png)
![HighCpuUtilization firing](docs/screenshots/cpu-alert-firing.png)
![Dashboard while the exporter was stopped](docs/screenshots/dashboard-node-down.png)

## Testing

Validate configuration:

```powershell
docker compose config --quiet
docker run --rm --entrypoint promtool -v "${PWD}/prometheus:/etc/prometheus:ro" prom/prometheus:v3.5.0 check config /etc/prometheus/prometheus.yml
```

Run the alert rule unit tests (synthetic metrics, no live system needed):

```powershell
docker run --rm --entrypoint promtool -v "${PWD}/prometheus:/etc/prometheus:ro" prom/prometheus:v3.5.0 test rules /etc/prometheus/tests/alert_rules_test.yml
```

Each unit test was also broken on purpose once, to confirm it fails when the rule would not fire:
[memory failed](docs/screenshots/promtool-memory-test-failed.png),
[memory passed](docs/screenshots/promtool-memory-test-passed.png),
[disk failed](docs/screenshots/promtool-disk-test-failed.png),
[disk passed](docs/screenshots/promtool-disk-test-passed.png).

Check live state:

```powershell
(Invoke-RestMethod http://localhost:9090/api/v1/targets).data.activeTargets | Select-Object scrapePool, health
(Invoke-RestMethod http://localhost:9090/api/v1/rules).data.groups.rules | Select-Object name, state, health
```

Reproduce the live alert tests:

```powershell
# NodeExporterDown (stop, wait about 2 minutes, then start again)
docker compose stop node-exporter
docker compose start node-exporter

# HighCpuUtilization (laptop gets hot; the container stops itself after 300 seconds)
docker run -d --rm --name cpu-stress alpine sh -c "for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16; do timeout 300 sh -c 'while :; do :; done' & done; wait"
```

The CPU test used 16 loops because the VM has 16 CPUs. Adjust the count to match `docker run --rm alpine nproc`.

## Troubleshooting

| Symptom | Check | Fix |
|---|---|---|
| `node-exporter` fails with "path / is mounted on / but it is not a shared or slave mount" | `docker compose up -d` output | Use `- /:/host:ro` without `rslave` (already done in this repo). Docker Desktop's VM root is not a shared mount. |
| A target shows DOWN | http://localhost:9090/targets, read `lastError` | Check `docker compose ps`, then `docker compose logs node-exporter` |
| Dashboard shows "No data" | Run `up` in Explore | If it returns nothing, Prometheus is not scraping. Check the target. Also check the time range. |
| Port already in use | `netstat -ano \| findstr ":9090 :9100 :3000"` | Stop the other process or change the host port in `docker-compose.yml` |
| Dashboard edits will not save | Expected: the dashboard is provisioned | Edit `grafana/dashboards/node-overview.json`. Grafana reloads it within about 30 seconds. |
| `docker compose` complains about `GRAFANA_ADMIN_PASSWORD` | Missing `.env` | `cp .env.example .env` and set a password |

## Cleanup

```powershell
docker compose down        # stop and remove containers, keep data
docker compose down -v     # also delete Prometheus and Grafana data volumes
```

## Limitations

- Tested only on Windows 11 with Docker Desktop (WSL2 backend), where the monitored "server" is the Docker Desktop VM.
- The network panel shows the exporter container's interface, not the laptop's.
- No Alertmanager, so alerts are visible in Prometheus but no notifications are sent.
- The memory and disk alerts were unit-tested, not triggered on a live system.
- Local lab only: no TLS or authentication on Prometheus, and ports are bound to localhost.