# DevOps Monitoring Stack

A reproducible infrastructure-monitoring project using **Prometheus, Node Exporter, Grafana, Alertmanager, Docker, and Docker Compose**.

## Architecture

```text
Node Exporter --metrics--> Prometheus --queries--> Grafana
                              |
                              +--alerts--> Alertmanager
```

## Features

- Automated multi-container deployment with Docker Compose
- Linux CPU, memory, disk, and network monitoring
- Automatically provisioned Prometheus data source
- Automatically provisioned Grafana dashboard
- Prometheus alert rules for node availability and resource thresholds
- Alertmanager integration
- Persistent volumes for monitoring data
- GitHub Actions validation for Compose and Prometheus configuration

## Prerequisites

- Docker Desktop
- Git
- A web browser

On Windows, run Docker Desktop using Linux containers and the WSL 2 backend.

## Run locally

Open PowerShell inside this repository.

```powershell
Copy-Item .env.example .env
docker compose pull
docker compose up -d
docker compose ps
```

Open:

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093
- Node Exporter metrics: http://localhost:9100/metrics

Grafana credentials are read from `.env`.

The dashboard is created automatically under:

```text
Dashboards -> DevOps Monitoring -> Linux Infrastructure Monitoring
```

## Verify the monitoring pipeline

1. In Prometheus, open **Status -> Target health**.
2. Confirm the `node-exporter`, `prometheus`, `alertmanager`, and `grafana` targets are UP.
3. Open Alertmanager after about one minute.
4. The `MonitoringStackDemo` test alert should appear.
5. Remove the demo rule after taking an alert screenshot.

To validate files manually:

```powershell
docker compose config
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml
docker exec prometheus promtool check rules /etc/prometheus/alert_rules.yml
```

## Generate temporary CPU activity

This starts a simple busy-loop container:

```powershell
docker run -d --name cpu-stress alpine sh -c "while true; do :; done"
```

Remove it after observing the dashboard:

```powershell
docker rm -f cpu-stress
```

## Stop the project

Stop containers while preserving data:

```powershell
docker compose down
```

Remove containers and monitoring volumes:

```powershell
docker compose down -v
```

## Screenshots to add

Add these to `screenshots/`:

1. Docker containers running
2. Prometheus target health
3. Grafana dashboard
4. Prometheus alert rules
5. Alertmanager alert
6. Repository structure

## Academic project background

This repository rebuilds and improves an earlier Linux VM-based academic monitoring project. The current version is containerized and reproducible through Docker Compose.

## Security note

This setup is intended for local demonstration and learning. Do not expose Grafana, Prometheus, Node Exporter, or Alertmanager directly to the public internet without authentication, TLS, firewall restrictions, and secure secret management.
