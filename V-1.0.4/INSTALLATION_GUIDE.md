# Abodi Sovereign Storage & Hardware Diagnostics Node Daemon
# Official Production Air-Gapped Installation Guide (Version 1.0.4-GA)

| Specification | Details |
| :--- | :--- |
| **Document Identifier** | `ARK-ABODI-INSTALL-V1.0.4` |
| **Product** | Abodi Sovereign Storage Node Daemon (`Abodi` / Service: `Aarkam.Abodi`) |
| **Release Version** | `v1.0.4-GA (V-1.0.4, Production Stable)` |
| **Target Runtime** | `.NET 10.0` (Self-Contained Single-File Native Binaries & OCI Container) |
| **Architectural Scope** | Rokka-Native Storage Node Gateway, Dual-Mode Kdouja SAT Substrate & Hardware Telemetry Engine |
| **Target Audience** | Datacenter Storage Engineers, Infrastructure Administrators, Defense Systems Engineers |
| **Compliance Level** | Saudi NCA ECC-2:2024, NCA CSCC-1:2023, FIPS 140-3 Zero-Trust Architecture |
| **Target Distribution** | Zero-Egress Air-Gapped Datacenters (Linux `x86_64`, Windows Server `x64`, OCI Container) |

---

## 1. System Overview & Sovereign Ecosystem Role

The **Abodi Sovereign Storage & Diagnostics Node Daemon (`v1.0.4-GA`)** is the storage node agent in the Aarkam V2 ecosystem. Installed on bare-metal hosts, VMs, or containers, Abodi bridges physical/virtual storage media (**Kdouja SAT** Direct I/O & LSM-Tree engine via **`Aarkam.Kdouja.SDK v1.0.5`**) with cluster-wide consensus and placement (**Rokka Storage Coordinator `v1.0.3-GA` / `v1.0.2+`**).

```mermaid
flowchart TB
    subgraph Management["Operator Administration"]
        AM["AM CLI (am v1.0.2+)<br/>[am node token create | am cluster fingerprint]"]
    end

    subgraph ControlPlane["Rokka Sovereign Control Plane (:57774)"]
        COORD["rokka-coordinator (v1.0.3-GA / v1.0.2+)<br/>Node Enrollment CA & Placement Quorum<br/>(https://rokka-coordinator.aarkam:57774)"]
    end

    subgraph StorageNode["Storage Node Host (Physical / VM / Container)"]
        subgraph AbodiAgent["Abodi Storage Node Daemon (v1.0.4 — :57775 / :57776)"]
            DIAG["Hardware Diagnostics & SMART Monitoring"]
            OUTBOX["SqliteTelemetryOutbox (WAL Mode)"]
            KSDK["Aarkam.Kdouja.SDK (v1.0.5)<br/>Embedded PageStore OR Standalone kdoujad (:57777 / :7777)<br/>+ Sovereign Activation (.arklic / .arkbundle)"]
        end
        DRIVES[("Storage Media<br/>(NVMe / SAS SSD JBOD)")]
    end

    AM ==>|"Generate Enrollment Token"| COORD
    AbodiAgent ==>|"1. Node Enrollment CSR (mTLS)"| COORD
    AbodiAgent ==>|"2. Compressed Telemetry & Heartbeats"| COORD
    COORD ==>|"3. Cauchy Chunk Read/Write Commands"| KSDK
    KSDK <==>|"O_DIRECT / FILE_FLAG_NO_BUFFERING"| DRIVES

    style Management fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#fff
    style ControlPlane fill:#022c22,stroke:#10b981,stroke-width:2px,color:#fff
    style StorageNode fill:#1c1917,stroke:#f59e0b,stroke-width:2px,color:#fff
    style AbodiAgent fill:#1e1b4b,stroke:#a855f7,stroke-width:2px,color:#fff
```

---

## 2. Ecosystem Version Compatibility Matrix & Host Requirements

### 2.1 Validated Version Compatibility Matrix
| Component / Package | Required Version | Artifact / Package Identifier | Role |
| :--- | :---: | :--- | :--- |
| **Aarkam Abodi Daemon** | **`v1.0.4-GA` (`V-1.0.4`)** | `abodi-v1.0.4-win-x64.zip` / `abodi-v1.0.4-linux-x64.zip` / `aarkam/aarkam.abodi:v1.0.4` | Node Diagnostics, Telemetry, Zero-Trust mTLS Gateway & Placement Agent |
| **Aarkam Rokka Coordinator** | **`v1.0.3-GA`** (`v1.0.2+`) | `rokka-v1.0.3-*` / `aarkam/aarkam.rokka:v1.0.3` (`Rokka.Contracts 1.0.2+`) | Distributed Consensus Coordinator, Node CA (`:57774`), Placement & Erasure Coding |
| **Aarkam Kdouja SAT Daemon** | **`v1.0.4+`** | `kdouja-v1.0.4-*` / `aarkam/aarkam.kdouja:v1.0.4` | Standalone LSM-Tree & Direct I/O Block Daemon (`kdoujad` on `:57777` mTLS / `:7777` local) |
| **`Aarkam.Kdouja.SDK` Suite** | **`1.0.5`** | `Aarkam.Kdouja.SDK` (`+ .Embedded`, `.Remote`, `.AspNetCore`) | Unified .NET 10 SDK abstracting `Embedded` and `Standalone` Kdouja modes + `.arklic`/`.arkbundle` activation |
| **`Aarkam.Kdouja.Primitives`** | **`1.0.6`** | `Aarkam.Kdouja.Primitives` (`Aarkam.Kdouja.Engine 2.0.0`) | Zero-allocation Direct I/O buffers & CRC32 parity primitives |
| **Aarkam AM CLI** | **`v1.0.2+`** | `am-v1.0.2-win-x64.zip` / `am-v1.0.2-linux-x64.zip` | Operator CLI (`am node token create`, `am node list`, `am cluster fingerprint`) |
| **Aarkam Ahmodi Core** | **`1.0.1`** | `Aarkam.Ahmodi` / `Aarkam.Ahmodi.Abstractions` | Vectorized Cauchy Reed-Solomon erasure coding primitives |

### 2.2 Hardware & Operating System Requirements
| Requirement | Windows Server (`win-x64`) | Linux (`linux-x64`) |
| :--- | :--- | :--- |
| **Supported OS** | Windows Server 2022 (Build 20348+), Windows Server 2025 (Build 26100+), Windows 10/11 Enterprise/Pro x64 (Build 19044+) | Ubuntu 22.04 / 24.04 LTS, Debian 12+, RHEL / Rocky / AlmaLinux 9+ (Kernel `>= 5.15`, `glibc >= 2.34`) |
| **CPU Architecture** | 64-bit `x64` (`AMD64`) | 64-bit `x86_64` (`amd64`) |
| **Memory (RAM)** | `2,048 MB` minimum (`16,384 MB+` recommended for production) | `2,048 MB` minimum (`8,192 MB+` recommended for production) |
| **Runtime** | Self-contained in `Abodi.exe` (`.NET 10.0` bundled) | Self-contained in `Abodi` (`.NET 10.0` bundled) |
| **Hardware Subsystems** | WMI Storage Management (`root\Microsoft\Windows\Storage` / `MSFT_PhysicalDisk`), `w32time` service | `smartmontools` (`smartctl`), `nvme-cli` (`nvme`), `util-linux` (`lsblk`), `libcap2-bin` (`setcap`), `pciutils`, `dmidecode`, `lm-sensors`, `iproute2`, `ethtool`, `libsqlite3-0` |
| **Disk Space** | `>= 10 GB` free on Outbox volume (`C:\ProgramData\Rokka\Outbox`); dedicated non-`C:` data volume in production | `>= 10 GB` free on Outbox volume (`/var/lib/rokka/outbox`); dedicated non-root data volume in production |

---

## 3. Standardized Endpoint Matrix

| Port | Protocol | Purpose | Access Scope |
| :--- | :--- | :--- | :--- |
| **`57775`** | gRPC / HTTP/2 (mTLS) | Kdouja Direct I/O Storage RPC (`KdoujaStorageService` & `NodeHealthService`) | Cluster Fabric (`rokka-gateway`, `rokka-coordinator`) |
| **`7775`** | gRPC / HTTP/2 Cleartext | Local Intra-Host Storage Loopback & Write-Lock Gate | Local Host Only (`127.0.0.1`) |
| **`57776`** | HTTPS / REST (mTLS) | Diagnostic API, SMART Queries, Predictive ML & Kdouja License Activation | Cluster Fabric (`rokka-coordinator`) |
| **`7776`** | HTTP / REST Cleartext | Local Liveness (`/api/v1/health/ping`) & Kdouja Health (`/healthz/kdouja`) | Local Host Only (`127.0.0.1`) |
| **`57777` / `7777`** | gRPC / HTTP/2 | Standalone `kdoujad` Daemon (`57777` HTTPS/mTLS, `7777` HTTP loopback — when `Kdouja:Mode = "Standalone"`) | Local Loopback / Sidecar / Cluster |

---

## 4. Identity, Hardware Footprint & Kdouja Activation

### 4.1 NodeCode & Sovereign Hardware Footprint (`ARK-FP-*` + `hw_*`)
Each storage node has:
1. **`NodeCode`:** A unique 15-character identifier (`XXXX-XXXX-XXXXX`, auto-generated if omitted or loaded from `appsettings.json`) bound to a SPIFFE X.509 certificate (`spiffe://aarkam.cluster/node/{NodeCode}`).
2. **Sovereign Hardware Footprint (`ARK-FP-XXXXXXXX-XXXXXXXX-XXXXXXXX`):** Identical across `am cluster fingerprint`, Rokka, and Abodi installers (`install-abodi.ps1` / `install-abodi.sh`). Primary MAC selection uses a deterministic 4-tier priority covering **Physical**, **VM**, and **Container** nodes (preferring active physical NICs over host virtual switches such as `vEthernet`, `docker0`, or `veth*`, while still supporting VM guest NICs and container `eth0` interfaces).
3. **Abodi Enrollment Hardware ID (`hw_<24-hex>`):** Displayed alongside `ARK-FP-*` (e.g., `ARK-FP-AD8FF9EE-77AEB122-F222165B (hw_32544cc670991e96b2ec431e)`) for Abodi node enrollment binding.

### 4.2 Kdouja `1.0.4` Sovereign Activation (`.arklic` / `.arkbundle`)
Starting with **`Aarkam.Kdouja.SDK 1.0.3+` (v1.0.4)**, the embedded Kdouja engine starts with a **30-day free trial** (up to 10 TB) or an **Aarkam-signed activation bundle** (`.arklic` / `.arkbundle`) hardware-locked to `ARK-FP-...`:
* **During Installation:** Pass `-LicenseFile <path>` (Windows) or `--license-file <path>` (Linux). The installer stages the bundle into the security directory and configures `Kdouja:Embedded:LicenseBundlePath` in `appsettings.Production.json`.
* **Via Environment Variable:** Set `KDOUJA_LICENSE_FILE=/path/to/node.arkbundle` (or `Kdouja__Embedded__LicenseBundlePath`).
* **At Runtime (Hot Apply & Inspection):**
  * Inspect license status & `ARK-FP-...`: `GET /api/v1/health/kdouja-license`
  * Apply or renew an activation bundle: `POST /api/v1/health/kdouja-license/apply` with `{ "bundlePath": "..." }` or `{ "bundleContent": "..." }`

### 4.3 mTLS Certificate Enrollment & Rotation
* Issue a single-use enrollment token via AM CLI:
  ```bash
  am node token create --node-code "NODE-01" --tier "SAT"
  ```
* `NodeEnrollmentBootstrapWorker` submits a local ECDSA P-256 CSR to the Rokka Coordinator CA (`:57774`), and `CertificateRotationWorker` automatically renews the mTLS certificate at ~65–75% of its validity window.

### 4.4 Mandatory Coordinator Hostname Resolution (`rokka-coordinator.aarkam`)

> [!IMPORTANT]
> **`-RokkaUrl` / `--rokka-url` defaults to `https://rokka-coordinator.aarkam:57774`, which is NOT automatically added to DNS or the OS `hosts` file.**
> If the node cannot resolve `rokka-coordinator.aarkam`, `Aarkam.Abodi` will wait before registering or sending heartbeats, and any node manually registered in Rokka will go `Offline` after 30 seconds.

Configure **one** of the following before starting `Aarkam.Abodi`:

| Deployment Topology | Required Configuration |
| :--- | :--- |
| **Multi-Node Cluster (Internal DNS)** | Create an internal DNS `A` record for `rokka-coordinator.aarkam` pointing to the Coordinator IP/VIP. |
| **Multi-Node (`hosts` file)** | Add `<COORDINATOR_IP> rokka-coordinator.aarkam` to the `hosts` file on the storage host, then restart `Aarkam.Abodi`. |
| **Single-Host / Lab (`hosts` file)** | Add `127.0.0.1 rokka-coordinator.aarkam` to the local `hosts` file, then restart `Aarkam.Abodi`. |
| **Direct IP Override** | Pass `-RokkaUrl "https://<COORDINATOR_IP>:57774"` / `--rokka-url "https://<COORDINATOR_IP>:57774"` to the installer. |

> [!WARNING]
> **Do not manually register Abodi nodes with port `7776` (`am cluster register --address "https://127.0.0.1:7776"`):**
> Port `7776` is Abodi's plaintext HTTP local diagnostics endpoint (HTTPS REST is `57776`; gRPC storage is `57775`). Once `Aarkam.Abodi` reaches the Coordinator, `StorageNodeWorker` automatically registers `:57775` and sends heartbeats every 15 seconds.

---

## 5. Pre-Flight Check

Run a non-destructive pre-flight check (architecture, OS, disk space, Node Footprint `ARK-FP-* (hw_*)`) before installing:
* **Windows (PowerShell):** `.\install-abodi.ps1 -CheckOnly`
* **Linux:** `sudo ./install-abodi.sh --check-only`

---

## 6. Linux Deployment (Automated `systemd` — Service: `Aarkam.Abodi`)

### Step 1: Unpack Release Archive
```bash
sudo mkdir -p /opt/rokka/abodi
cd /opt/rokka/abodi
sudo unzip abodi-v1.0.4-linux-x64.zip -d /opt/rokka/abodi
sudo chmod +x /opt/rokka/abodi/Abodi /opt/rokka/abodi/install-abodi.sh
```

### Step 2: Execute Automated Installer
```bash
# Option A: Embedded Kdouja Mode (Default — In-Process Direct I/O PageStore)
# Add --license-file "/path/to/node.arkbundle" to activate a sovereign license bundle
sudo /opt/rokka/abodi/install-abodi.sh \
  --rokka-url "https://rokka-coordinator.aarkam:57774" \
  --enrollment-token "<YOUR_ENROLLMENT_TOKEN>" \
  --storage-dir "/mnt/nvme_data01/rokka_storage" \
  --license-file "/path/to/node.arkbundle"

# Option B: Standalone Kdouja SAT Daemon Mode (Connects to local kdoujad on :7777 or mTLS :57777)
sudo /opt/rokka/abodi/install-abodi.sh \
  --rokka-url "https://rokka-coordinator.aarkam:57774" \
  --enrollment-token "<YOUR_ENROLLMENT_TOKEN>" \
  --storage-dir "/mnt/nvme_data01/rokka_storage" \
  --storage-mode Standalone \
  --kdouja-endpoint "http://127.0.0.1:7777"
```

### Step 3: Verify Service & Activation
```bash
sudo systemctl status Aarkam.Abodi
curl -s http://127.0.0.1:7776/api/v1/health/ping
curl -s http://127.0.0.1:7776/healthz/kdouja
```

---

## 7. Windows Server Deployment (Automated PowerShell — Service: `Aarkam.Abodi`)

### Step 1: Unpack Release Archive
```powershell
Expand-Archive -Path .\abodi-v1.0.4-win-x64.zip -DestinationPath "C:\Program Files\Aarkam\Abodi" -Force
Set-Location "C:\Program Files\Aarkam\Abodi"
```

### Step 2: Execute Automated Installer
Open PowerShell as **Administrator** and run:
```powershell
# Option A: Embedded Kdouja Mode (Default)
# Add -LicenseFile "C:\path\to\node.arkbundle" to activate a sovereign license bundle
.\install-abodi.ps1 `
  -RokkaUrl "https://rokka-coordinator.aarkam:57774" `
  -EnrollmentToken "<YOUR_ENROLLMENT_TOKEN>" `
  -StorageDir "D:\Rokka\Storage" `
  -LicenseFile "C:\path\to\node.arkbundle" `
  -StartService

# Option B: Standalone Kdouja SAT Mode (kdoujad.exe on :7777 or mTLS :57777)
.\install-abodi.ps1 `
  -RokkaUrl "https://rokka-coordinator.aarkam:57774" `
  -EnrollmentToken "<YOUR_ENROLLMENT_TOKEN>" `
  -StorageDir "D:\Rokka\Storage" `
  -StorageMode "Standalone" `
  -KdoujaEndpoint "http://127.0.0.1:7777" `
  -StartService
```

### Step 3: Verify Windows Service
```powershell
Get-Service -Name "Aarkam.Abodi"
curl.exe -s http://127.0.0.1:7776/api/v1/health/ping
curl.exe -s http://127.0.0.1:7776/healthz/kdouja
```

---

## 8. Docker & Docker Compose Deployment

> [!NOTE]
> Inside a container, `rokka-coordinator.aarkam` is **not** automatically resolvable unless `abodi-node` shares the Docker network with `aarkam-rokka` (with a network alias), sets `extra_hosts: ["rokka-coordinator.aarkam:<COORDINATOR_IP>"]`, or overrides `AgentConfiguration__RokkaUrl` and `Storage__CoordinatorAddress`. To pass an activation bundle into a container, mount it and set `KDOUJA_LICENSE_FILE=/run/secrets/node.arkbundle`. See [DOCKER_README.md](../DOCKER_README.md) for full examples.

```bash
# Embedded Mode (Single Container — Default)
docker compose up -d

# Standalone Mode (Abodi v1.0.4 + kdoujad Sidecar)
KDOUJA_MODE=Standalone docker compose --profile standalone up -d
```

---

## 9. Cluster Verification via AM CLI

1. **Confirm Abodi Agent Connected to Coordinator:**
   - **Windows:** Check `C:\ProgramData\Rokka\Logs\Abodi\agent-log-*.txt` for `Successfully registered node '<NodeCode>' with Rokka Coordinator.`
   - **Linux:** `sudo journalctl -u Aarkam.Abodi -n 50 --no-pager`
2. **Verify Node Fleet Registration (node stays `Online` > 60s):**
   ```bash
   am node list
   ```
3. **Inspect Physical Drive Telemetry:**
   ```bash
   am node inspect --node-code "NODE-01"
   ```
