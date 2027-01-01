# Project 2A — Secure Linux Server Provisioning

## 1. Project Status

- Technical Status: COMPLETE
- Documentation Status: Pending final Git review and publication
- Readiness for Project 2B: READY
- Last Verified: January 1, 2027
- Environment: Local infrastructure engineering lab

### Objective

Provision and validate three independent Linux virtual machines
to establish a reproducible infrastructure environment for
networking, security, configuration management, and future
automation projects.

The environment consists of:

- control — Administration and orchestration server
- stable — Stable workload server
- canary — Controlled testing and validation server

The virtual machines were originally provisioned on the
administration workstation and subsequently migrated to a
dedicated compute host to address resource constraints.

## 2. Compute Host Inventory

| Component | Verified Configuration |
|---|---|
| Operating System | Windows 11 Pro |
| OS Build | 26300 |
| Processor | AMD Ryzen 7 3700X |
| Physical CPU Cores | 8 |
| Logical Processors | 16 |
| Usable Physical Memory | 31.89 GiB |
| Storage Capacity | Approximately 930 GiB |
| Current Free Storage | 542.31 GiB |
| Hypervisor | Oracle VirtualBox |
| VirtualBox Version | 7.2.24r175303 |
| Recovery Snapshot | pre-project-2a — verified present |

### Resource Capacity Validation

| Measurement | Observed Result |
|---|---:|
| Available RAM before starting VMs | 20.72 GiB |
| Available RAM with all three VMs running | 17.32 GiB |
| Total configured guest RAM | 6 GiB |
| Total configured guest vCPUs | 6 |
| Concurrent VM startup | PASS |

The original administration workstation was limited to
approximately 16 GB of physical RAM.

The migration to the dedicated compute host resolved the
observed capacity constraint for concurrent operation
of the three current virtual machines.

Storage measurements above reflect the post-migration
environment rather than the original pre-build measurement.

## 3. Installation Media Verification

| Component | Result |
|---|---|
| Distribution | Ubuntu Server |
| Release | 26.04.1 LTS |
| Architecture | AMD64 |
| Installation Media | ubuntu-26.04.1-live-server-amd64.iso |
| Checksum Algorithm | SHA-256 |
| Checksum Comparison | MATCH |
| GPG Signature Verification | Good signature |
| GPG Exit Code | 0 |
| Original Verification Date | November 28, 2026 |
| Checksum Revalidation Date | January 1, 2027 |

### Verified ISO SHA-256

CC8A95CDE20F6CED61A322420DE00F10CC3C90CED545DAA46CB9C1A117F1D927

### Recorded Software Sources

- https://releases.ubuntu.com/26.04.1/
- https://releases.ubuntu.com/26.04.1/SHA256SUMS
- https://releases.ubuntu.com/26.04.1/SHA256SUMS.gpg

The calculated ISO checksum matched the retained checksum
manifest. GPG reported a valid signature from the Ubuntu
CD Image Automatic Signing Key.

The historical GPG transcript contains a local key-trust
warning. Signature validity and independent verification
of the publisher's key identity are separate controls.

Original verification records are retained in private
evidence storage.

## 4. Virtual Machine Inventory

| Property | Control | Stable | Canary |
|---|---|---|---|
| Hostname | control | stable | canary |
| Operating System | Ubuntu 26.04.1 LTS | Ubuntu 26.04.1 LTS | Ubuntu 26.04.1 LTS |
| vCPUs | 2 | 2 | 2 |
| Configured RAM | 2048 MiB | 2048 MiB | 2048 MiB |
| Virtual Disk Capacity | 25 GiB | 25 GiB | 25 GiB |
| Disk Format | VDI | VDI | VDI |
| Allocation | Dynamic | Dynamic | Dynamic |
| Firmware | EFI | EFI | EFI |
| Adapter 1 | NAT | NAT | NAT |
| Adapter 2 | Disabled | Disabled | Disabled |
| Power State at Verification | Running | Running | Running |
| Failed Systemd Units | 0 | 0 | 0 |

### Guest Storage Validation

| Server | Root Filesystem | Root Capacity | Available | Utilization |
|---|---|---:|---:|---:|
| Control | Standard partition | 24 GiB | 17 GiB | 26% |
| Stable | LVM | 11 GiB | 4.8 GiB | 54% |
| Canary | LVM | 11 GiB | 5.1 GiB | 50% |

The configured virtual disk capacity is not necessarily
equal to the currently allocated physical storage or
root filesystem capacity.

Control retains a snapshot differencing-disk chain.
Its base VDI alone does not represent its complete
storage footprint.

## 5. Identity and SSH Validation

| Identity Control | Result |
|---|---|
| Unique hostnames | PASS |
| Unique VirtualBox VM UUIDs | PASS |
| Unique guest machine IDs | PASS |
| Unique network adapter MAC addresses | PASS |
| Unique ED25519 host-key fingerprints | PASS |

Raw identifiers and fingerprints are retained in
private evidence rather than published in this repository.

### SSH Service Validation

| Control | Control VM | Stable VM | Canary VM |
|---|---|---|---|
| OpenSSH Server Installed | No | Yes | Yes |
| SSH Configuration Validated | N/A | PASS | PASS |
| Port 22 Listening | No | Yes | Yes |
| SSH Socket Active | N/A | Yes | Yes |

Control intentionally retains its SSH-client-only baseline.

Stable and Canary use socket-activated OpenSSH services.
An inactive ssh.service does not indicate failure when
ssh.socket is active and the SSH port is listening.

Inter-server SSH connectivity will be validated in
Project 2B.

## 6. Architecture Decisions

### Preserve the Control Server

The existing Control virtual machine was preserved as
the administration and troubleshooting baseline.

Its recovery snapshot remains available.

### Independent Server Provisioning

Stable and Canary were provisioned independently rather
than relying on an unprepared clone containing duplicated
operating-system identities.

Identity uniqueness was subsequently validated.

### Standardized Resource Allocation

Each server uses:

- 2 virtual CPUs
- 2048 MiB configured RAM
- 25 GiB dynamically allocated VDI
- EFI firmware

### Separate Compute and Administration Roles

The desktop functions as the dedicated compute host.

The laptop remains the administration workstation for
repository management, documentation, and remote access.

The original source VM copies must not be operated
concurrently with their migrated counterparts.

## 7. Current Network Architecture

Each virtual machine currently uses an independent
VirtualBox NAT adapter for outbound network access.

| Server | NAT IPv4 Address |
|---|---|
| Control | 10.0.2.15/24 |
| Stable | 10.0.2.15/24 |
| Canary | 10.0.2.15/24 |

The addresses are duplicated because each virtual
machine operates within a separate NAT environment.

### Observed NAT Limitation

A route lookup for 10.0.2.15 on Control identified
the destination as a local address.

A successful ping to 10.0.2.15 therefore demonstrated
local connectivity rather than communication with
another virtual machine.

This establishes the need for a dedicated private
inter-server network.

## 8. Planned Project 2B Architecture

Project 2B will introduce a second adapter using
the VirtualBox internal network named infra-lab.

| Server | Planned Private IPv4 Address |
|---|---|
| Control | 10.10.10.10/24 |
| Stable | 10.10.10.11/24 |
| Canary | 10.10.10.12/24 |

Design requirements:

- Adapter 1 retains NAT for outbound connectivity.
- Adapter 2 provides isolated inter-server communication.
- The private subnet is 10.10.10.0/24.
- No default gateway is configured on Adapter 2.
- No DNS server is configured on Adapter 2.
- The NAT adapter retains default-route and DNS functions.
- Inter-server SSH and network isolation are validated.

This architecture represents the planned Project 2B
configuration, not the currently deployed configuration.

## 9. Migration and Change Management

The provisioning environment was migrated through two
separate remediation change windows:

1. Migration Readiness
2. Migration Execution

Supporting documentation:

- [Change Window 1](../project-2a-remediation/change-window-1-migration-readiness.md)
- [Change Window 2](../project-2a-remediation/change-window-2-migration-execution.md)

The destination environment was subsequently validated
for guest startup, identity uniqueness, resource capacity,
storage, network configuration, and service health.

This acceptance applies to the local learning lab.
It does not represent production security certification.

## 10. Provisioning Acceptance Checklist

- [x] Installation media checksum matched.
- [x] Three independent virtual machines available.
- [x] All three virtual machines boot concurrently.
- [x] Unique guest hostnames verified.
- [x] Unique guest machine IDs verified.
- [x] Unique VM UUIDs verified.
- [x] Unique MAC addresses verified.
- [x] Unique SSH host fingerprints verified.
- [x] Stable and Canary SSH configurations validated.
- [x] No failed systemd units observed.
- [x] Resource allocations documented.
- [x] Control recovery snapshot verified.
- [x] NAT networking limitation demonstrated.
- [x] Sufficient current compute and storage capacity.
- [ ] Final repository review and publication.

## 11. Final Readiness Decision

**READY FOR PROJECT 2B — PRIVATE NETWORK ARCHITECTURE**

The three-server environment satisfies the observed
technical provisioning acceptance criteria.

The remaining administrative action is final
documentation review and publication.

The next project will establish private inter-server
connectivity while retaining the validated provisioning
baseline.

No additional migration or server reinstallation is
required.