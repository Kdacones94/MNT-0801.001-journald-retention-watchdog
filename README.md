category: Logs & Telemetry
script number: MNT-0801.001

# MNT-0801.001: journald-retention-watchdog

## Project Summary
Caps systemd-journald disk/runtime usage via drop-in and checks watched unit health. Distributed as a named Git submodule (`submodules/MNT-0801.001-journald-retention-watchdog`) within [`Kdacones94/Debian-Systemd-Example-Services`](https://github.com/Kdacones94/Debian-Systemd-Example-Services.git) for Debian 13 (Trixie).

## Package Dependencies
Required Debian packages for this submodule and runtime service:

| Package | Role & Purpose |
| :--- | :--- |
| `systemd` | Required runtime/tooling package for `MNT-0801.001` |
| `coreutils` | Required runtime/tooling package for `MNT-0801.001` |

## Directory Structure
```text
submodules/MNT-0801.001-journald-retention-watchdog/
├── bin/
│   └── MNT-0801.001-journald-retention-watchdog.sh          # Main idempotent administration script
├── systemd/
│   ├── MNT-0801.001-journald-retention-watchdog.service     # Hardened oneshot systemd service unit
│   └── MNT-0801.001-journald-retention-watchdog.timer       # Recurring systemd timer unit
├── metadata/
│   ├── manifest.json             # Submodule metadata and dependencies
│   └── MANIFEST.sha256           # SHA-256 checksums of repository files
├── .env.example                  # Default environment variable template
├── .gitignore                    # Git ignore patterns
├── CHANGELOG.md                  # Release changelog
├── LICENSE                       # MIT License
└── README.md                     # Submodule documentation
```

## File Descriptions & Target Locations
| Repository File | Installed Path on Debian | Purpose |
| :--- | :--- | :--- |
| `bin/MNT-0801.001-journald-retention-watchdog.sh` | `/usr/local/sbin/MNT-0801.001-journald-retention-watchdog.sh` | Idempotent Bash script (`0750`). |
| `systemd/MNT-0801.001-journald-retention-watchdog.service` | `/etc/systemd/system/MNT-0801.001-journald-retention-watchdog.service` | Hardened `oneshot` service (`0644`). |
| `systemd/MNT-0801.001-journald-retention-watchdog.timer` | `/etc/systemd/system/MNT-0801.001-journald-retention-watchdog.timer` | Recurring `systemd` timer (`*-*-* 00/6:00:00`, `0644`). |
| `.env.example` | `/etc/default/MNT-0801.001-journald-retention-watchdog` | Configuration overrides (`0640`). |

## Setup Instructions
```bash
git submodule add https://github.com/Kdacones94/MNT-0801.001-journald-retention-watchdog.git submodules/MNT-0801.001-journald-retention-watchdog
sudo install -m 0750 bin/MNT-0801.001-journald-retention-watchdog.sh /usr/local/sbin/
sudo install -m 0640 .env.example /etc/default/MNT-0801.001-journald-retention-watchdog
sudo install -m 0644 systemd/MNT-0801.001-journald-retention-watchdog.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now MNT-0801.001-journald-retention-watchdog.timer
```
