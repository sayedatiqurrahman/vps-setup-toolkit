```text
╔═════════════════════════════════════════════════════════════════════════╗
║  __     ______  ____    ____  _____ _   _ _____ ___ _   _ _____ _       ║
║  \ \   / /  _ \/ ___|  / ___|| ____| \ | |_   _|_ _| \ | | ____| |      ║
║   \ \ / /| |_) \___ \  \___ \|  _| |  \| | | |  | ||  \| |  _| | |      ║
║    \ V / |  __/ ___) |  ___) | |___| |\  | | |  | || |\  | |___| |___   ║
║     \_/  |_|   |____/  |____/|_____|_| \_| |_| |___|_| \_|_____|_____|  ║
╚═════════════════════════════════════════════════════════════════════════╝
```

# VPS SENTINEL

**VPS Setup Toolkit** — one command to prepare, secure and maintain a Linux VPS.

> Powered by **Programming Light** · Developed by **Sayed Atiqur Rahman**

VPS Sentinel installs only what you select, keeps inbound access restrictive by default, and safely coexists with Docker, Dokploy, Coolify, Traefik, UFW and existing nftables rulesets. It is open source under the MIT license.

> The original specification, [`complete-vps-setup-security-guide.md`](complete-vps-setup-security-guide.md), is kept intact and remains the primary design reference.

## Table of contents

- [Quick installation](#quick-installation)
- [Usage](#usage)
- [How it works](#how-it-works)
  - [Firewall-first workflow](#firewall-first-workflow)
  - [Automatic Docker / Traefik ingress](#automatic-docker--traefik-ingress)
  - [Container network doctor](#container-network-doctor)
  - [Firewall security model](#firewall-security-model)
- [Menu options](#menu-options)
- [Configuration paths](#configuration-paths)
- [Troubleshooting](#troubleshooting)
- [Development and tests](#development-and-tests)
- [Contributing](#contributing)
- [License](#license)
- [Appendix](#appendix)
  - [Alternative installation methods](#alternative-installation-methods)
  - [Supported systems](#supported-systems)

## Quick installation

Run this on your **Linux VPS**. Windows/macOS can be used as client machines to SSH into the VPS; the toolkit itself manages Linux servers only.

**Linux VPS / Linux or macOS client (already on VPS shell):**

```bash
sudo -i bash -c 'curl -fsSL https://raw.githubusercontent.com/sayedatiqurrahman/vps-setup-toolkit/v1.3.0/install.sh -o install.sh && bash install.sh'
```

**Windows PowerShell (SSH to VPS, then run):**

```powershell
ssh root@your-vps
sudo -i bash -c 'curl -fsSL https://raw.githubusercontent.com/sayedatiqurrahman/vps-setup-toolkit/v1.3.0/install.sh -o install.sh && bash install.sh'
```

**Windows CMD (SSH to VPS, then run):**

```bat
ssh root@your-vps
sudo -i bash -c "curl -fsSL https://raw.githubusercontent.com/sayedatiqurrahman/vps-setup-toolkit/v1.3.0/install.sh -o install.sh && bash install.sh"
```

**Remote one-liner from Windows PowerShell / macOS / Linux client:**

```bash
ssh root@your-vps "sudo -i bash -c 'curl -fsSL https://raw.githubusercontent.com/sayedatiqurrahman/vps-setup-toolkit/v1.3.0/install.sh -o install.sh && bash install.sh'"
```

Pinned to release `v1.3.0`; installer verifies archive SHA-256 against the published `checksums` branch before install.

The installer places the toolkit in `/usr/local/lib/vps-setup-toolkit`, creates the `vps-setup` launcher, and opens the interactive menu.

Start it again any time with:

```bash
sudo vps-setup
```

> On a fresh VPS, choose **1) Base VPS Setup** first. The toolkit will ask you to configure the firewall before it installs anything else.

## Usage

```bash
sudo vps-setup                       # interactive menu
sudo vps-setup run 1,3,9 --yes       # non-interactive; --yes is explicit confirmation
sudo vps-setup status                # read-only status report
sudo vps-setup service menu          # Unified Service Access (host + containers)
sudo vps-setup dns list              # DNS/domain routing and Cloudflare origin rules
sudo vps-setup network status        # Docker, Swarm, MTU and managed MSS rules
sudo vps-setup network diagnose --container web --target api.example.test:443
```

Enter several category numbers at the prompt, separated by commas — for example `2,3,4,9`. You always see a summary and confirm before anything is installed.

## How it works

### Firewall-first workflow

Any selection that installs or configures a service (menu items **1-8**) follows this order:

1. **Before installation** — you are asked to configure UFW/nftables basics: default-deny inbound, default-allow outbound, baseline SSH/HTTP/HTTPS rules, the managed nftables chain and the persistent watcher. This happens first so applications do not fail later because of missing database, mail or Docker rules.
2. **Services are installed** in the order you selected.
3. **After installation** — you are asked again to configure UFW/nftables and choose outbound service access:
   - `1` — choose services **one by one** (SMTP, IMAP, MySQL, Redis, S3, ...), with a `y/N` prompt per category;
   - `2` — allow all **standard/reputed** services (Web/API, DNS, NTP, SSH/Git, SMTP, IMAP, POP3, SMS API);
   - `3` — allow all 20 documented categories (still outbound-only);
   - `0` — skip.

`vps-setup run <ids> --yes` applies the safe defaults automatically. Set `VPS_SETUP_SKIP_FIREWALL=1` to opt out of both automatic steps.

### Automatic Docker / Traefik ingress

Selecting Docker Engine, Dokploy or Coolify (menu items **3, 4, 5**) enables managed ingress rules for `docker_gwbridge` automatically. The watcher keeps them live after reboots and bridge re-creation:

- `DOKPLOY-INGRESS` — public TCP 80/443, already DNATed, WAN → `docker_gwbridge` → Traefik IPv4.
- `DOKPLOY-RETURN` — established/related traffic back from Traefik to the WAN interface.

The Traefik address is detected from the running container when possible; otherwise `TRAEFIK_IP` from `/etc/default/vps-setup` is used (default `10.0.2.2`). You never need to insert these rules by hand.

### Container network doctor

Every Docker-related install path (Docker Engine, Dokploy and Coolify) also:

1. Initializes Docker Swarm only when the node is `inactive`. An already `active` Swarm is left untouched; `pending`, `locked` and `error` states are reported, never reinitialized. Set `VPS_SETUP_SWARM_ADVERTISE_ADDR` to choose the advertise IP, or let the toolkit detect the WAN IPv4.
2. Enables the **Sentinel Container Network Doctor** and its reconciliation loop.

The doctor compares host and container DNS, TCP, TLS and application probes, inventories container network attachments/MTUs, and reads proxy settings with credentials redacted. It uses the ports already allowed by the outbound firewall selector: an explicit `NETWORK_TARGET_PORT` wins, one allowed TCP port is auto-selected, interactive runs choose among multiple allowed ports, and non-interactive runs use the first allowed port deterministically.

Diagnosis is read-only. A repair is only proposed for an MTU/MSS failure when the MTU evidence supports it. After `--dry-run` and explicit typed approval, the doctor installs one scoped TCP MSS clamp per discovered Docker bridge in the toolkit-owned `VPS-SENTINEL-MSS` mangle chain, verifies fresh connections, and rolls back automatically if verification fails. It never disables UFW/nftables, flushes a full ruleset, changes physical MTUs, recreates Swarm networks, opens databases/Docker API, or disables TLS verification.

```bash
sudo vps-setup network status
sudo vps-setup network containers
sudo vps-setup network diagnose --container <id-or-name> --target host.example.test:443 --protocol https
sudo vps-setup network repair --container <id-or-name> --target host.example.test:443 --dry-run
sudo vps-setup network repair --container <id-or-name> --target host.example.test:443 --apply
sudo vps-setup network verify --container <id-or-name> --target host.example.test:443
sudo vps-setup network rollback [change-id]
```

Menu 14 exposes the same actions. See [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md#container-works-on-host-but-not-inside-docker) for a safe investigation sequence.

### Firewall security model

- **Outbound selection** adds explicit `ufw allow out` rules and permits those destination ports in the toolkit-owned `inet cloud_dev vps_docker_forward` nftables chain for detected Docker bridges.
- **Host inbound** rules are managed separately through UFW, optionally restricted to a trusted IPv4/CIDR. Blank source means public and always requires confirmation; sensitive ports require typed authorization.
- **The managed nftables chain** is the only chain this toolkit flushes. It inserts at most one `jump vps_docker_forward` rule (comment `VPS-MANAGED-DOCKER-JUMP`) into an existing parent chain, validates generated rules with `nft -c` before applying them, and never creates a competing table/policy if the documented `inet cloud_dev forward` chain is missing.
- **The watcher** reconciles the chain every 15 seconds using live interface/subnet discovery. It runs as `vps-firewall-watch.service` under systemd, or as a managed cron entry on non-systemd Linux systems.

Full details: [`docs/FIREWALL.md`](docs/FIREWALL.md).

## Menu options

| Menu | Component | Details |
|---|---|---|
| 1 | Base utilities | Package index for the detected manager, core tools, UFW defaults, detected SSH port preserved |
| 2 | Node.js + PM2 | NodeSource 18/20/22 (default 22), npm, optional pnpm, global PM2 |
| 3 | Docker Engine | Docker CE, Compose/Buildx plugins, Swarm, network doctor, firewall watcher, Traefik ingress |
| 4 | Dokploy | Official installer launcher, Swarm, network doctor, managed Traefik 80/443 ingress |
| 5 | Coolify | Official installer launcher, Swarm and network doctor; mutually intentional with Dokploy |
| 6 | PHP + Nginx | Distro PHP-FPM (or chosen X.Y), common extensions, Nginx |
| 7 | WordPress prerequisites | Nginx/PHP and required extensions; WordPress deployed separately |
| 8 | SSH security | Checklist, read-only audit, optional hardening, Fail2ban |
| 9 | Firewall service manager | 20 outbound categories + custom TCP/UDP, add/remove/apply |
| 10 | Custom ports | Trusted-source or explicitly public host inbound UFW rules |
| 11 | Repair and recovery | Config/UFW/nftables/watcher repair, ruleset restore |
| 12 | System status | OS, components, services, UFW, bridges, managed chain, watcher |
| 13 | Uninstall | Choose: toolkit only (keep config) or toolkit with all configuration and managed firewall rules |
| 14 | Container Network Doctor | Status, containers, diagnosis, dry-run/apply repair, verification, rollback, reconciliation |
| 15 | Unified Service Access | 58-service outbound catalog for VPS host + Docker containers, presets, custom ports, audit/repair |
| 16 | DNS & Domain Routing (Cloudflare) | Domain-to-app records, Cloudflare origin IP allow rules, Traefik/Docker label guidance |

Dokploy and Coolify selected together require an extra typed confirmation; they are never installed together automatically.

## Configuration paths

| Path | Purpose |
|---|---|
| `/usr/local/lib/vps-setup-toolkit` | Installed toolkit files |
| `/usr/local/sbin/vps-setup` | Menu launcher |
| `/etc/default/vps-setup` | Persistent config (same path as the original guide) |
| `/etc/vps-setup/` | State (host inbound rules, nftables rules and validation diagnostics, MSS rules, service access, DNS domains/token/origin rules, network change log) |
| `/var/log/vps-setup/` | Setup and watcher logs |
| `/var/backups/vps-setup/` | Timestamped backups of modified files/rulesets |

## Troubleshooting

```bash
sudo vps-setup status
sudo ufw status verbose
sudo nft -a list chain inet cloud_dev vps_docker_forward
systemctl status vps-firewall-watch.service          # systemd hosts
crontab -l | grep vps-setup                           # cron fallback
journalctl -u vps-firewall-watch.service -n 100 --no-pager
ip -br -4 addr | grep -E 'docker|br-'

# Host works but a container fails:
sudo vps-setup network status
sudo vps-setup network containers
sudo vps-setup network diagnose --container <id-or-name> --target host.example.test:443
sudo vps-setup network verify --container <id-or-name> --target host.example.test:443
```

If `inet cloud_dev forward` is absent, set `NFT_TABLE`/`NFT_PARENT` in `/etc/default/vps-setup` to an existing table/chain after reviewing `nft list ruleset`. The toolkit deliberately will not create a competing firewall policy.

More details: [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).

## Development and tests

```bash
bash -n $(find . -name '*.sh' -type f)
bash tests/run-tests.sh
```

The suite covers validation, firewall behaviour, container network diagnosis/repair/rollback (stubbed `docker`/`ip`/`iptables`/`ufw`/`nft`/`systemctl`) and OS/package-manager detection via `/etc/os-release` fixtures. It never touches a real firewall, container or package. See [`tests/`](tests).

## Contributing

VPS Sentinel is open source and contributions are welcome — bug reports, docs fixes, new service catalog entries and tests are all valuable. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full guide.

## License

MIT — see [`LICENSE`](LICENSE).

---

## Appendix

The sections below are for advanced setups. The [quick installation](#quick-installation) above is all most users need.

### Alternative installation methods

<details>
<summary>Install from a local git clone</summary>

```bash
git clone https://github.com/sayedatiqurrahman/vps-setup-toolkit.git
cd vps-setup-toolkit
sudo bash install.sh --source-dir "$PWD"
```

Add `--install-only` to install without opening the menu.

</details>

<details>
<summary>Archive verification (SHA-256 or GPG)</summary>

The pinned [quick installation](#quick-installation) verifies SHA-256 automatically. For a custom ref or archive, supply the hash explicitly:

```bash
curl -fsSL https://raw.githubusercontent.com/sayedatiqurrahman/vps-setup-toolkit/v1.3.0/install.sh -o install.sh
export VPS_SETUP_REF=main
export VPS_SETUP_ARCHIVE_SHA256="<sha256-of-archive-tar.gz>"
sudo bash install.sh
```

Or with a detached signature:

```bash
export VPS_SETUP_SIGNATURE_URL="https://example.invalid/vps-setup-toolkit.tar.gz.asc"
export VPS_SETUP_GPG_KEY_URL="https://example.invalid/signing-key.asc"
sudo bash install.sh
```

A custom ref/archive without a supplied hash or signature is rejected by default. For local testing only, `--allow-unverified` or `VPS_SETUP_ALLOW_UNVERIFIED=1` permits an unverified download and prints a warning.

</details>

<details>
<summary>Installer environment variables</summary>

| Variable | Purpose | Default |
|---|---|---|
| `VPS_SETUP_REPO_URL` | GitHub repo used to build the codeload URL | `https://github.com/sayedatiqurrahman/vps-setup-toolkit` |
| `VPS_SETUP_REF` | Branch/tag for the archive | `v1.3.0` (pinned release) |
| `VPS_SETUP_ARCHIVE_URL` | Explicit archive URL (any host) | derived from repo URL |
| `VPS_SETUP_ARCHIVE_SHA256` | Expected archive SHA-256 | published checksum for pinned release |
| `VPS_SETUP_SIGNATURE_URL` | Detached GPG signature URL | unset |
| `VPS_SETUP_GPG_KEY_URL` | Signing key URL | unset |
| `VPS_SETUP_ALLOW_UNVERIFIED=1` | Testing only: allow unverified download | unset (verification required) |
| `VPS_SETUP_HOME` | Install directory override | `/usr/local/lib/vps-setup-toolkit` |
| `VPS_SETUP_INSTALL_ONLY=1` | Install without launching menu | unset |
| `ALLOW_UNSUPPORTED_OS=1` | Permit vendor-specific steps on non-primary OS families | unset |
| `VPS_SETUP_SKIP_FIREWALL=1` | Skip automatic firewall steps in `run --yes` | unset |
| `VPS_SETUP_SWARM_ADVERTISE_ADDR` | Advertise address used when initializing an inactive Swarm | detected WAN IPv4 |
| `VPS_SETUP_NO_NETWORK_AUTO_REPAIR=1` | Do not enable the network doctor on Docker install paths | unset |
| `VPS_SETUP_NETWORK_STATE` | Override the desired MSS rules state path | `/etc/vps-setup/network-mss.rules` |
| `VPS_SETUP_NETWORK_CHANGES` | Override the network change log path | `/etc/vps-setup/network-changes.log` |

</details>

### Supported systems

**Target OS (VPS): any Linux server.** It reads `/etc/os-release`, detects OS family, package manager and init system at runtime, and degrades gracefully outside the Debian/Ubuntu test matrix.

| OS family | Package manager | Status |
|---|---|---|
| Debian 12/13, Ubuntu 22.04/24.04 | apt | Primary test matrix |
| Other Debian derivatives | apt | Best-effort apt path |
| RHEL family (RHEL, CentOS, Rocky, AlmaLinux, Fedora, Amazon Linux) | dnf/yum | Best-effort; vendor-specific steps need `ALLOW_UNSUPPORTED_OS=1` |
| openSUSE / SLES | zypper | Best-effort |
| Arch / Manjaro | pacman | Best-effort |
| Alpine | apk | Best-effort |
| Unrecognized Linux | auto-detected | Best-effort; missing packages are reported |

**Client OS (run SSH/install command from):** Windows PowerShell/CMD, macOS, or Linux — any system with SSH/curl can trigger the remote Linux install command. Native Windows/macOS server execution is not supported because the toolkit manages Linux packages, systemd, UFW and nftables. Without systemd, the watcher falls back to a managed cron entry. Docker signed repos support `amd64`, `arm64`, `armhf`, `i386`, `riscv64`, `s390x`; other architectures use distro packages.

More detail: [`docs/INSTALLATION.md`](docs/INSTALLATION.md).
