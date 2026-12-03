# Aarkam Abodi Release Notes (`v1.0.5`)

| Release Metadata | Specification |
| :--- | :--- |
| **Product** | Aarkam Abodi — Sovereign Storage & Diagnostics Node Agent |
| **Release Version** | `v1.0.5` (`V-1.0.5-GA`) |
| **Release Date** | December 2026 |
| **Supported Platforms** | Linux `x86_64`, Windows Server `x64`, Docker (`linux/amd64`) |
| **Compatible Ecosystem** | Rokka `v1.0.5`, AM CLI `v1.0.5`, Kdouja `v1.0.7` |
| **Official Repository** | `https://github.com/aarkamio/Aarkam.Abodi` |
| **Official Docker Image** | `aarkam/aarkam.abodi:v1.0.5` |

---

## 1. Key Achievements in `v1.0.5`

- **Seamless Operator Session Support**: Abodi diagnostics and management endpoints now work directly with active Rokka Coordinator operator sessions established via `am auth login`, making cluster-wide node diagnostics smoother without extra credential steps.
- **Upgraded Storage Substrate (`Kdouja v1.0.7`)**: Both Embedded and Standalone modes now align with **Aarkam Kdouja `v1.0.7`**, delivering improved throughput, stability, and updated cluster license compatibility.
- **Streamlined, Security-Clean Installers**: Installation scripts (`install-abodi.sh` and `install-abodi.ps1`) have been refactored into pure deployment scripts with zero security logic in shell, cleaner staging for pre-provisioned token and license files, and canonical hardware fingerprint retrieval directly from the compiled Abodi binary.
- **Refactored Documentation & Clearer Installation Experience**: Updated product README, simplified step-by-step installation guide, and cleaner Docker Hub deployment documentation.

---

## 2. How to Use the Updates

### Using Operator Sessions with Abodi Diagnostics
Once signed in with AM CLI, operator sessions automatically authenticate against Abodi node endpoints:
```bash
am auth login --username <operator-username>
am abodi smart <NODE_CODE>
am diagnose node <NODE_CODE>
```

### Installing or Upgrading to `v1.0.5`
**Linux (`x86_64`):**
```bash
sha256sum -c SHA256SUMS.txt
unzip abodi-v1.0.5-linux-x64.zip -d abodi-install
cd abodi-install && chmod +x install-abodi.sh
sudo ./install-abodi.sh --rokka-url "https://rokka-coordinator.aarkam:57774" --storage-dir "/mnt/nvme/aarkam"
```

**Windows Server (`x64`):**
```powershell
Expand-Archive -Path .\abodi-v1.0.5-win-x64.zip -DestinationPath .\abodi-install
cd .\abodi-install
.\install-abodi.ps1 -RokkaUrl "https://rokka-coordinator.aarkam:57774" -StorageDir "D:\rokka_storage"
```

**Docker:**
```bash
docker pull aarkam/aarkam.abodi:v1.0.5
export ABODI_API_KEY="<your-operator-managed-api-key>"
docker compose up -d
```

### Retrieving Node Fingerprint for Activation
```bash
# Linux
/opt/rokka/abodi/Abodi --fingerprint

# Windows
& "C:\Program Files\Aarkam\Abodi\Abodi.exe" --fingerprint
```

---

## 3. Distribution Packages & Integrity Manifest (`V-1.0.5`)

| Package | Platform | Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **`abodi-v1.0.5-linux-x64.zip`** | Linux `x86_64` | `48.17 MB` | `29220905627124c554d3ef79f20fa43219031abe7552a982cc33f1e979c3a8f7` |
| **`abodi-v1.0.5-win-x64.zip`** | Windows Server `x64` | `48.97 MB` | `5306293cd376c3f08a709035ff9d947478083d278c139862dc66018d59b7988a` |

> Full checksum manifest is published in [`SHA256SUMS.txt`](./SHA256SUMS.txt).
