# Control Server Operational Baseline

## 1. System Configuration

| Component | Verified Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox 7.2.12 |
| Host Operating System | Windows 11 Pro |
| Virtual Machine | control |
| Architecture | x86-64 |
| Virtual CPUs | 2 |
| Allocated Memory | 2048 MB |
| Virtual Disk | 25 GB dynamically allocated VDI |
| Storage Controller | SATA |
| Firmware | EFI |
| Operating System | Ubuntu Server 26.04.1 LTS installation media |
| Hostname | control |
| Administrative Account | infraadmin |
| Root Filesystem | ext4 |
| EFI Filesystem | FAT32 |

The infraadmin account performs privileged administrative operations using sudo.

## 2. Software and Update State

- Package metadata refreshed using sudo apt update.
- Available package upgrades reviewed and applied.
- Server rebooted following the update process.
- Git version 2.53.0 verified.
- OpenSSH client version 10.2p1 verified.
- OpenSSH server was not installed during provisioning.
- No additional application workloads were deployed.

## 3. Network Configuration

| Component | Configuration |
|---|---|
| Adapter 1 | Ordinary NAT |
| Linux Interface | enp0s3 |
| Interface State | UP |
| Address Assignment | DHCP |
| Observed IPv4 Address | 10.0.2.15/24 |
| Default Gateway | 10.0.2.2 |
| DNS Management | systemd-resolved |
| DNS Resolution | Operational |
| Adapter 2 | Disabled |
| Internal Network | Not created |

Adapter 1 provides outbound connectivity for operating system updates, DNS resolution, and repository access.

DNS resolution uses the resolver configuration supplied through the network environment. Private upstream resolver identifiers are intentionally omitted from public documentation.

Adapter 2 remains disabled until Project 2.

## 4. Service Health

The original operational baseline recorded 17 running services and zero failed systemd units.

Following controlled network failures and targeted recovery, the final system health check confirmed zero failed units.

Running services and listening sockets were inspected to establish their operational purpose.

## 5. Justified Network Sockets

| Port | Protocol | Service | Purpose |
|---|---|---|---|
| 53 | TCP and UDP | systemd-resolved | Local DNS resolution |
| 68 | UDP | DHCP client | Dynamic network configuration |
| 323 | UDP | chronyd | Local time synchronization control |

No inbound SSH listener on port 22 was observed during final baseline validation.

## 6. Recovery Snapshots

| Snapshot | Purpose |
|---|---|
| control-pre-boot-test | Preserves the initial VM configuration before installation media testing |
| control-pre-troubleshooting | Preserves a healthy operational state before controlled network failures |

Targeted recovery procedures were preferred over snapshot restoration when the root cause could be repaired directly.

## 7. Operational Validation

The following checks established the recovered operational baseline:

- ip -brief address: Verified active interface and assigned addresses.
- ip route show: Verified the default route.
- ping -c 3 10.0.2.2: Verified gateway reachability.
- resolvectl status enp0s3: Inspected resolver configuration.
- resolvectl query ubuntu.com: Verified successful DNS resolution.
- systemctl --failed --no-pager: Confirmed zero failed units.
- sudo ss -tulpn: Inspected listening and receiving network sockets.

## 8. Supporting Evidence

- evidence/control-system.txt
- evidence/control-services.txt
- evidence/control-sockets.txt
- evidence/control-packages.tsv
- evidence/control-network.txt
- evidence/host-resource-audit.txt
- evidence/ubuntu-iso-verification.txt
- docs/troubleshooting-journal.md

## 9. Security and Configuration Boundaries

- Installation media verified before deployment.
- Ordinary NAT retained instead of bridged networking.
- Minimal network service footprint maintained.
- Temporary DNS override removed after troubleshooting.
- Sensitive system identifiers excluded from public evidence.
- No passwords, private keys, or authentication tokens stored in the repository.

This baseline represents the intended Project 1 configuration. Future infrastructure changes should be validated against this reference before establishing a new baseline.
