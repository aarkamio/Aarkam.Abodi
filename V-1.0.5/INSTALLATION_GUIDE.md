# Aarkam Abodi Installation & Deployment Guide (`V-1.0.5`)

This guide walks you step-by-step through installing, configuring, verifying, and upgrading **Aarkam Abodi `v1.0.5`** on **Linux (`x86_64`)**, **Windows Server (`x64`)**, and **Docker**.

All release archives contain **self-contained `.NET 10` binaries** — no separate `.NET` runtime download or internet access is required.

---

## 1. Prerequisites & Port Overview

### System Requirements
- **Architecture:** 64-bit `x86_64` / `amd64`
- **OS:** Ubuntu 22.04/24.04 LTS, Debian 12+, RHEL/Rocky/AlmaLinux 9+, or Windows Server 2022/2025
- **Memory:** Minimum 2 GB RAM (8 GB+ recommended for production storage nodes)
- **Storage:** Dedicated non-OS NVMe/SSD/HDD partition recommended for storage data (≥ 10 GB free for telemetry outbox)
- **Network:** Reachable **Aarkam Rokka Coordinator (`v1.0.5`)** on port `57774`

### Network Ports

| Port | Protocol | Usage |
| :---: | :--- | :--- |
| **`57775`** | gRPC (HTTPS / mTLS) | Storage data plane (inbound from Rokka Gateway/Coordinator) |
| **`7775`** | gRPC (HTTP/2) | Local host storage endpoint |
| **`57776`** | HTTPS REST | Node diagnostics & management API |
| **`7776`** | HTTP REST | Local liveness health endpoint (`/api/v1/health/ping`) |

> **Security Note:** The Abodi installation scripts (`install-abodi.sh` and `install-abodi.ps1`) are pure deployment scripts. They never generate cryptographic keys, certificates, or hardware fingerprints in shell. Supply your pre-provisioned enrollment token file, activation bundle, or environment credentials separately.

---

## 2. Linux Installation (`install-abodi.sh`)

### Step 1: Verify & Extract the Release Archive
```bash
# Verify SHA-256 integrity against SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt

# Extract bundle
unzip abodi-v1.0.5-linux-x64.zip -d abodi-install
cd abodi-install
chmod +x install-abodi.sh
```

### Step 2: Run the Installer
```bash
# Standard production install (Embedded Kdouja v1.0.7)
sudo ./install-abodi.sh \
  --rokka-url "https://rokka-coordinator.aarkam:57774" \
  --storage-dir "/mnt/nvme/aarkam/storage"

# Install with pre-provisioned enrollment token file and license bundle
sudo ./install-abodi.sh \
  --node-code "NODE-0001-PROD1" \
  --rokka-url "https://rokka-coordinator.aarkam:57774" \
  --storage-dir "/mnt/nvme/aarkam/storage" \
  --token-file "/secure/bootstrap-enrollment.token" \
  --license-file "/secure/aarkam.arkbundle"

# Standalone Kdouja daemon mode
sudo ./install-abodi.sh \
  --rokka-url "https://rokka-coordinator.aarkam:57774" \
  --storage-dir "/mnt/nvme/aarkam/storage" \
  --storage-mode Standalone \
  --kdouja-endpoint "http://127.0.0.1:7777"
```

### Step 3: Verify Service & Node Identity
```bash
# Check systemd service status
sudo systemctl status Aarkam.Abodi

# Print canonical hardware fingerprint from the compiled binary
/opt/rokka/abodi/Abodi --fingerprint

# Probe health endpoints
curl -s http://127.0.0.1:7776/api/v1/health/ping
curl -s http://127.0.0.1:7776/healthz/kdouja
```

### Linux Installer Options (`install-abodi.sh`)

| Option | Default | Description |
| :--- | :--- | :--- |
| `--node-code <id>` | Auto-assigned `XXXX-XXXX-XXXXX` | Unique 15-character node code |
| `--rokka-url <url>` | `https://rokka-coordinator.aarkam:57774` | Rokka Coordinator endpoint |
| `--storage-dir <path>` | `/var/lib/rokka/storage` | Primary storage directory (dedicated non-OS drive recommended) |
| `--storage-mode <mode>` | `Embedded` | Kdouja storage mode: `Embedded` or `Standalone` |
| `--kdouja-endpoint <url>` | `http://127.0.0.1:7777` | Standalone Kdouja endpoint (used with `--storage-mode Standalone`) |
| `--token-file <path>` | *(none)* | Copies pre-provisioned enrollment token file into `/var/lib/rokka/security` |
| `--license-file <path>` | *(none)* | Copies pre-provisioned `.arkbundle` / `.arklic` into `/var/lib/rokka/security` |
| `--master-key-file <path>` | *(none)* | Path to operator-managed cluster master key file |
| `--source <path>` | Current directory | Path to extracted binary directory or `abodi-v1.0.5-linux-x64.zip` |
| `--install-dir <path>` | `/opt/rokka/abodi` | Binary installation path |
| `--allow-os-partition` | Off | Allow OS partition storage (lab/evaluation only) |
| `--disable-direct-io` | Off | Disable `O_DIRECT` (useful on virtualized filesystems) |
| `--skip-firewall` | Off | Skip UFW / firewalld port rules |
| `--skip-hosts-entry` | Off | Skip automatic `/etc/hosts` entry for local `.aarkam` hostnames |
| `--skip-start` | Off | Register and enable systemd unit without starting it |
| `--offline` | Off | Air-gapped mode (skips online package manager calls) |
| `--check-only` | Off | Run pre-flight hardware and compatibility checks only |

---

## 3. Windows Server Installation (`install-abodi.ps1`)

### Step 1: Verify & Extract the Release Archive
Open **PowerShell as Administrator**:
```powershell
# Verify SHA-256 checksum against SHA256SUMS.txt
Get-FileHash .\abodi-v1.0.5-win-x64.zip -Algorithm SHA256

# Extract bundle
Expand-Archive -Path .\abodi-v1.0.5-win-x64.zip -DestinationPath .\abodi-install
cd .\abodi-install
```

### Step 2: Run the Installer
```powershell
# Standard production install (Embedded Kdouja v1.0.7)
.\install-abodi.ps1 `
  -RokkaUrl "https://rokka-coordinator.aarkam:57774" `
  -StorageDir "D:\rokka_storage"

# Install with pre-provisioned token file and license bundle
.\install-abodi.ps1 `
  -NodeCode "NODE-0001-WIN01" `
  -RokkaUrl "https://rokka-coordinator.aarkam:57774" `
  -StorageDir "D:\rokka_storage" `
  -TokenFile "C:\Secure\bootstrap-enrollment.token" `
  -LicenseFile "C:\Secure\aarkam.arkbundle"

# Standalone Kdouja daemon mode
.\install-abodi.ps1 `
  -RokkaUrl "https://rokka-coordinator.aarkam:57774" `
  -StorageDir "D:\rokka_storage" `
  -StorageMode Standalone `
  -KdoujaEndpoint "http://127.0.0.1:7777"
```

### Step 3: Verify Service & Node Identity
```powershell
# Check Windows Service status
Get-Service -Name "Aarkam.Abodi"

# Print canonical hardware fingerprint from the compiled binary
& "C:\Program Files\Aarkam\Abodi\Abodi.exe" --fingerprint

# Probe health endpoints
Invoke-RestMethod http://127.0.0.1:7776/api/v1/health/ping
Invoke-RestMethod http://127.0.0.1:7776/healthz/kdouja
```

### Windows Installer Parameters (`install-abodi.ps1`)

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `-NodeCode` | Auto-assigned `XXXX-XXXX-XXXXX` | Unique 15-character node code |
| `-RokkaUrl` | `https://rokka-coordinator.aarkam:57774` | Rokka Coordinator endpoint |
| `-StorageDir` | Auto-selected non-OS drive | Dedicated storage data directory |
| `-StorageMode` | `Embedded` | Kdouja storage mode: `Embedded` or `Standalone` |
| `-KdoujaEndpoint` | `http://127.0.0.1:7777` | Standalone Kdouja endpoint |
| `-TokenFile` | *(none)* | Copies pre-provisioned enrollment token file into security directory |
| `-LicenseFile` | *(none)* | Copies pre-provisioned `.arkbundle` / `.arklic` into security directory |
| `-MasterKeyFile` | *(none)* | Path to operator-managed cluster master key file |
| `-SourcePath` | Script directory | Path to extracted binaries or `abodi-v1.0.5-win-x64.zip` |
| `-InstallDir` | `C:\Program Files\Aarkam\Abodi` | Target installation directory |
| `-AllowOsPartition` | Off | Permit C: drive storage (evaluation only) |
| `-DisableDirectIO` | Off | Disable unbuffered Direct I/O on virtualized disks |
| `-SkipFirewall` | Off | Skip Windows Defender Firewall rules |
| `-SkipHostsEntry` | Off | Skip automatic local hosts entry |
| `-SkipStartService` | Off | Register Windows Service without starting it |
| `-CheckOnly` | Off | Run pre-flight checks without modifying the system |

---

## 4. Multi-Node Hostname Resolution

If your Rokka Coordinator runs on another server, map `rokka-coordinator.aarkam` to the Coordinator's LAN IP in your internal DNS server (recommended) or host file:

- **Linux (`/etc/hosts`):** `<COORDINATOR_IP> rokka-coordinator.aarkam`
- **Windows (`C:\Windows\System32\drivers\etc\hosts`):** `<COORDINATOR_IP> rokka-coordinator.aarkam`

Alternatively, pass the Coordinator IP directly using `--rokka-url "https://<COORDINATOR_IP>:57774"` (Linux) or `-RokkaUrl "https://<COORDINATOR_IP>:57774"` (Windows).

---

## 5. Docker Deployment

See [`DOCKER_README.md`](./DOCKER_README.md) for complete `docker compose` and `docker run` deployment examples.

---

## 6. Upgrading from Earlier Versions

1. Download and verify `abodi-v1.0.5-linux-x64.zip` or `abodi-v1.0.5-win-x64.zip`.
2. Re-run `install-abodi.sh` (Linux) or `install-abodi.ps1` (Windows). The installer automatically stops the existing `Aarkam.Abodi` service, preserves your existing `NodeCode`, storage data, and security directory, upgrades the binary, and restarts the service.
3. Confirm node status from AM CLI:
   ```bash
   am node list
   am diagnose node <NODE_CODE>
   ```

---

## 7. Troubleshooting

| Symptom | Resolution |
| :--- | :--- |
| Node appears `Offline` in `am node list` | Verify `rokka-coordinator.aarkam:57774` resolves and is reachable over TCP, then restart `Aarkam.Abodi`. |
| `AllowOsPartition` rejection on lab machine | Re-run installer with `--allow-os-partition` (Linux) or `-AllowOsPartition` (Windows), or specify a non-OS `--storage-dir` / `-StorageDir`. |
| Health check fails after startup | Inspect logs: `sudo journalctl -u Aarkam.Abodi -n 50 --no-pager` (Linux) or Windows Event Viewer / `C:\ProgramData\Aarkam\Logs\Abodi`. |
