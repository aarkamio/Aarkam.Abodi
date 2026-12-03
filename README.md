# Aarkam Abodi — Sovereign Storage & Diagnostics Node Agent (`v1.0.5`)

[![Version](https://img.shields.io/badge/version-abodi--v1.0.5-blue.svg?style=for-the-badge&logo=semver)](https://github.com/aarkamio/Aarkam.Abodi)
[![Docker Image](https://img.shields.io/badge/docker-aarkam%2Faarkam.abodi%3Av1.0.5-2496ED.svg?style=for-the-badge&logo=docker)](https://hub.docker.com/r/aarkam/aarkam.abodi)
[![Kdouja Engine](https://img.shields.io/badge/Kdouja-v1.0.7-purple.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Kdouja)
[![Rokka Fabric](https://img.shields.io/badge/Rokka-v1.0.5-008080.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Rokka)
[![Platform](https://img.shields.io/badge/Platform-Linux%20x64%20%7C%20Windows%20x64-333333.svg?style=for-the-badge&logo=linux)](https://github.com/aarkamio/Aarkam.Abodi)
[![Air-Gapped](https://img.shields.io/badge/Network-100%25%20Air--Gapped-darkgreen.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Abodi)

**Aarkam Abodi (`v1.0.5`)** is the autonomous storage node agent and hardware diagnostics daemon for the **Aarkam Sovereign Storage Fabric**. Deployed on every storage server (bare metal, VM, or container), Abodi connects storage hosts to **Aarkam Rokka (`v1.0.5`)**, manages local **Kdouja (`v1.0.7`)** storage substrates, and streams continuous hardware health telemetry and predictive drive diagnostics.

> **v1.0.5 Documentation:** [Installation Guide](./V-1.0.5/INSTALLATION_GUIDE.md) · [Docker Deployment Guide](./DOCKER_README.md) · [v1.0.5 Release Notes](./V-1.0.5/RELEASE_NOTES.md) · [Checksums](./V-1.0.5/SHA256SUMS.txt)

---

## Key Capabilities

- **Dual-Mode Storage Engine (`Kdouja v1.0.7`)**: Run in **Embedded Mode** (single-service deployment with built-in storage engine) or **Standalone Mode** (connecting to a dedicated `kdoujad` sidecar or local daemon).
- **Predictive Hardware Diagnostics**: Monitors NVMe/SATA S.M.A.R.T. health, drive wear, thermals, CPU, memory, and NIC metrics with automatic drive quarantine before failure.
- **Unified Operator Access**: Seamlessly integrates with Rokka Coordinator operator sessions and AM CLI diagnostics (`am abodi`, `am diagnose node`).
- **100% Air-Gapped Ready**: Self-contained Linux x64 and Windows Server x64 binaries with zero external internet dependencies and zero host runtime prerequisites.

---

## Ecosystem Compatibility (`v1.0.5`)

| Component | Version | Service / Container | Default Ports |
| :--- | :---: | :--- | :---: |
| **Aarkam Abodi** | **`v1.0.5`** | `Aarkam.Abodi` / `aarkam/aarkam.abodi:v1.0.5` | `57775`, `57776`, `7775`, `7776` |
| **Aarkam Rokka** | **`v1.0.5`** | `Aarkam.Rokka` / `aarkam/aarkam.rokka:v1.0.5` | `57774`, `7774`, `57772`, `7772` |
| **Aarkam Kdouja** | **`v1.0.7`** | `KdoujaServer` / `aarkam/aarkam.kdouja:v1.0.7` | `57777`, `7777` |
| **Aarkam AM CLI** | **`v1.0.5`** | `am` / `aarkam/aarkam.am:v1.0.5` | — |

---

## Quick Start

### Linux x64
```bash
sha256sum -c SHA256SUMS.txt
unzip abodi-v1.0.5-linux-x64.zip -d abodi-install
cd abodi-install && chmod +x install-abodi.sh
sudo ./install-abodi.sh --rokka-url "https://rokka-coordinator.aarkam:57774" --storage-dir "/mnt/nvme/aarkam"
```

### Windows Server x64
```powershell
Expand-Archive -Path .\abodi-v1.0.5-win-x64.zip -DestinationPath .\abodi-install
cd .\abodi-install
.\install-abodi.ps1 -RokkaUrl "https://rokka-coordinator.aarkam:57774" -StorageDir "D:\rokka_storage"
```

### Docker
```bash
docker pull aarkam/aarkam.abodi:v1.0.5
# See DOCKER_README.md and docker-compose.yml for full container deployment
```

---

## Verification & Node Identity

After installation, retrieve the node fingerprint from the compiled binary and verify local health:

```bash
# Linux
/opt/rokka/abodi/Abodi --fingerprint
curl -s http://127.0.0.1:7776/api/v1/health/ping
```

```powershell
# Windows
& "C:\Program Files\Aarkam\Abodi\Abodi.exe" --fingerprint
Invoke-RestMethod http://127.0.0.1:7776/api/v1/health/ping
```

---

## Release Archives (`V-1.0.5`)

- **Linux x64:** `V-1.0.5/abodi-v1.0.5-linux-x64.zip` + `V-1.0.5/install-abodi.sh`
- **Windows x64:** `V-1.0.5/abodi-v1.0.5-win-x64.zip` + `V-1.0.5/install-abodi.ps1`
- **Integrity Manifest:** `V-1.0.5/SHA256SUMS.txt`
- **License:** See [`LICENSE`](./LICENSE)
