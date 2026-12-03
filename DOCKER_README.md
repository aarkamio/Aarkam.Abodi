<div align="center">

# Aarkam Abodi — Sovereign Storage & Diagnostics Node Daemon (`v1.0.5`)
### Rokka-Native Storage Node Agent, Dual-Mode Kdouja Substrate & Hardware Telemetry Engine

[![Version](https://img.shields.io/badge/version-v1.0.5--GA-blue.svg?style=for-the-badge&logo=semver)](https://github.com/aarkamio/Aarkam.Abodi)
[![Docker Image](https://img.shields.io/badge/docker-aarkam%2Faarkam.abodi%3Av1.0.5-2496ED.svg?style=for-the-badge&logo=docker)](https://hub.docker.com/r/aarkam/aarkam.abodi)
[![Kdouja Engine](https://img.shields.io/badge/Kdouja-v1.0.7-purple.svg?style=for-the-badge)](https://hub.docker.com/r/aarkam/aarkam.kdouja)
[![Rokka Fabric](https://img.shields.io/badge/Rokka-v1.0.5-008080.svg?style=for-the-badge)](https://hub.docker.com/r/aarkam/aarkam.rokka)
[![Target OS](https://img.shields.io/badge/platform-Linux%20x64-333333.svg?style=for-the-badge&logo=linux)](https://github.com/aarkamio/Aarkam.Abodi)
[![Air-Gapped](https://img.shields.io/badge/network-100%25%20Air--Gapped-darkgreen.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Abodi)

</div>

---

## 1. Overview

**Aarkam Abodi (`v1.0.5`)** is the storage node daemon deployed on every storage server in the **Aarkam Sovereign Storage Fabric**. Running inside an OCI container or on bare metal, Abodi provides:

1. **Storage Node Gateway (`:57775` / `:57776`)**: Connects to **Aarkam Rokka (`v1.0.5`)** and serves storage data-plane and diagnostics requests.
2. **Dual-Mode Kdouja (`v1.0.7`) Integration**: Operates in **Embedded Mode** (in-process storage engine inside the Abodi container) or **Standalone Sidecar Mode** (paired with `aarkam/aarkam.kdouja:v1.0.7`).
3. **Hardware Diagnostics & Predictive Health**: Collects NVMe/SATA S.M.A.R.T., CPU, memory, thermal, and network telemetry and reports health status to the cluster.

---

## 2. Version Compatibility Matrix

| Component | Version / Tag | Container Image | Ports |
| :--- | :---: | :--- | :---: |
| **Aarkam Abodi** | **`v1.0.5`** (`latest`) | `aarkam/aarkam.abodi:v1.0.5` | `57775`, `57776`, `7775`, `7776` |
| **Aarkam Rokka** | **`v1.0.5`** (`latest`) | `aarkam/aarkam.rokka:v1.0.5` | `57774`, `7774`, `57772`, `7772` |
| **Aarkam Kdouja** | **`v1.0.7`** (`latest`) | `aarkam/aarkam.kdouja:v1.0.7` | `57777`, `7777` |
| **Aarkam AM CLI** | **`v1.0.5`** (`latest`) | `aarkam/aarkam.am:v1.0.5` | — |

---

## 3. Quick Start

```bash
docker pull aarkam/aarkam.abodi:v1.0.5
# or
docker pull aarkam/aarkam.abodi:latest
```

### Option A: Docker Compose (Recommended)

Set your operator-managed credentials in `.env` (never hardcode secrets in compose files):

```bash
export ABODI_API_KEY="<your-operator-managed-api-key>"

# Embedded storage mode (default)
docker compose up -d

# Standalone Kdouja v1.0.7 sidecar mode
export KDOUJA_MODE="Standalone"
export KDOUJA_API_KEY="<your-kdouja-api-key>"
docker compose --profile standalone up -d
```

### Option B: Direct `docker run`

```bash
docker run -d \
  --name abodi-node \
  --restart unless-stopped \
  --cap-add SYS_RAWIO \
  --cap-add SYS_ADMIN \
  --device /dev:/dev \
  --add-host rokka-coordinator.aarkam:<COORDINATOR_LAN_IP> \
  -p 7775:7775 -p 57775:57775 \
  -p 7776:7776 -p 57776:57776 \
  -v /mnt/nvme/aarkam/storage:/var/lib/aarkam/storage \
  -v /etc/aarkam/security:/var/lib/aarkam/security \
  -v abodi_outbox:/var/lib/aarkam/outbox \
  -v abodi_logs:/var/log/aarkam/abodi \
  -v /sys:/sys:ro \
  -v /proc:/proc:ro \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e AgentConfiguration__NodeCode="NODE-0001-PROD1" \
  -e AgentConfiguration__RokkaUrl="https://rokka-coordinator.aarkam:57774" \
  -e ABODI_API_KEY="<your-operator-managed-api-key>" \
  -e Kdouja__Mode="Embedded" \
  aarkam/aarkam.abodi:v1.0.5
```

---

## 4. Port Reference

| Port | Protocol | Purpose |
| :---: | :--- | :--- |
| **`57775`** | gRPC (HTTPS / mTLS) | Cluster storage data plane |
| **`7775`** | gRPC (HTTP/2) | Local host data plane |
| **`57776`** | HTTPS REST | Diagnostics & management API |
| **`7776`** | HTTP REST | Local liveness probe (`/api/v1/health/ping`) |

---

## 5. Key Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `AgentConfiguration__NodeCode` | — | Unique 15-character storage node code (e.g. `NODE-0001-PROD1`) |
| `AgentConfiguration__RokkaUrl` | `https://rokka-coordinator.aarkam:57774` | Target Rokka Coordinator endpoint |
| `ABODI_API_KEY` | *(required)* | Operator-managed node API key |
| `Kdouja__Mode` | `Embedded` | Storage engine mode (`Embedded` or `Standalone`) |
| `Kdouja__Embedded__BaseDirectory` | `/var/lib/aarkam/storage/kdouja` | Persistent directory for embedded Kdouja storage |
| `Kdouja__Standalone__Endpoint` | `http://kdoujad:7777` | Standalone Kdouja daemon endpoint |
| `DOTNET_CLI_TELEMETRY_OPTOUT` | `1` | Keeps container 100% zero-egress |

---

## 6. Health Verification & Node Fingerprint

```bash
# Query canonical hardware fingerprint from the compiled binary
docker exec abodi-node /app/Abodi --fingerprint

# Check liveness and storage health
curl -s http://127.0.0.1:7776/api/v1/health/ping
curl -s http://127.0.0.1:7776/healthz/kdouja
```

---

## 7. Persistent Volumes

| Container Path | Purpose | Recommendation |
| :--- | :--- | :--- |
| `/var/lib/aarkam/storage` | Storage shards & Kdouja data | Bind-mount to dedicated non-OS NVMe/SSD drive |
| `/var/lib/aarkam/security` | Node certificates, enrollment token & activation bundle | Persistent volume (`0700`) |
| `/var/lib/aarkam/outbox` | Local telemetry buffer | Persistent volume |
| `/var/log/aarkam/abodi` | Structured rolling logs | Persistent volume or host log directory |
