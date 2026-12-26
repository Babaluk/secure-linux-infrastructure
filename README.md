# Secure Linux Infrastructure

## Project Purpose

This six-project learning path develops practical infrastructure engineering skills through Linux administration, secure provisioning, networking, traffic analysis, and infrastructure troubleshooting.

1. Provision a Linux control server.
2. Provision a three-server Linux lab.
3. Wire a dual-adapter VirtualBox lab.
4. Configure a private Linux network.
5. Inspect Linux traffic and network isolation.
6. Break and recover a three-server network.

## Project 1: Linux Infrastructure Control Server

Manually provisioned an Ubuntu Server virtual machine, verified installation media, established an operational baseline, and diagnosed four controlled insfrastructure experiments using evidence-driven troubleshooting.

## Tools and Versions

- Windows 11 Pro
- Oracle VirtualBox 7.2.12
- Ubuntu Server 26.04.1 LTS installation media
- Git 2.53.0
- OpenSSH client 10.2p1
- GnuPG
- GNU vi/Vim-compatible editor

## Verified Operational Baseline

| Component | Configuration |
|---|---|
| Hostname | control |
| Architecture | x86-64 |
| Virtual CPUs | 2 |
| Memory | 2048 MB |
| Storage | 25 GB dynamic VDI |
| Firmware | EFI |
| Administrative user | infraadmin |
| Adapter 1 | Ordinary NAT with DHCP |
| Adapter 2 | Disabled |
| Default gateway | 10.0.2.2 |
| DNS resolution | Operational |
| Failed systemd units | 0 |
| Inbound SSH server | Not installed |

## Security Decisions

- Verified installation media using SHA-256 checksums and GPG signature verification.
- Validated the signing-key fingerprint.
- Retained ordinary NAT instead of bridged networking to avoid unnecessary direct LAN exposure.
- Maintained a minimal service footprint.
- Used temporary configuration changes for controlled DNS troubleshooting.
- Preserved recovery snapshots.
- Sanitized evidence before public disclosure.

## Evidence Index

The following files form the planned Project 1 documentation and evidence package.

| File | Purpose |
|---|---|
| docs/architecture.md | Current and planned infrastructure architecture |
| docs/control-baseline.md | Verified server configuration |
| docs/troubleshooting-journal.md | Incident investigations and recovery |
| docs/project-2-handoff.md | Next project deployment plan |
| evidence/control-system.txt | System inventory |
| evidence/control-services.txt | Service inventory |
| evidence/control-sockets.txt | Listening socket inventory |
| evidence/control-packages.tsv | Installed package inventory |
| evidence/control-network.txt | Recovered network baseline |
| evidence/host-resource-audit.txt | Sanitized host resource assessment |
| evidence/ubuntu-iso-verification.txt | Installation media verification |
| assessments/project-1-knowledge-check.md | Independent assessment questions |

## Troubleshooting Summary

| Incident | Root Cause | Recovery |
|---|---|---|
| Missing boot media | No attached bootable operating system or installation media | Attached verified Ubuntu ISO |
| Disconnected Adapter 1 | Virtual adapter configured as Not attached | Restored ordinary NAT |
| DNS resolution failure | Incorrect runtime DNS resolver | Reverted per-link DNS override | Memory under-allocation | RAM reduced from 2048 to 1024 | Restored control-pre-resource-test snapshot |

Recovery was validated through system inspection, interface addressing, routing, gateway connectivity, DNS resolution, and service health checks.

## Security Notice

Passwords, private SSH keys, authentication tokens, sensitive host information, and raw Windows audit data must remain outside this repository.

This repository documents a personal infrastructure learning environment, not a production deployment. Project 2 infrastructure remains planned and has not yet been deployed.

## Project 1 Lessons Learned

- Software integrity and authenticity must be verified before deploying infrastructure.
- Establishing a known-good operational baseline makes configuration drift and infrastructure failures easier to identify.
- Network interface state, IP addressing, routing, gateway reachability, and DNS resolution must be investigated separately.
- Evidence-driven troubleshooting helps isolate root causes instead of treating downstream symptoms.
- Targeted recovery is preferable to restoring an entire system when the root cause is understood.
- Ordinary NAT provides outbound connectivity, while the planned Internal Network will support isolated server-to-server communication.
- Sensitive information must be removed before entering public version-control history.
- Configuration validation and functional validation are both necessary to confirm successful recovery.
- Resource under-allocation can reduce available capacity without causing an immediate outage.
- Snapsshots provide a repeatable method for restoring a known-good infrastructure configuration.



### Project 2A Remediation — Secure Infrastructure Migration

**Status:** Complete

Migrated three Ubuntu Server virtual machines from a laptop
to a dedicated desktop virtualization host using a controlled,
security-conscious migration process.

**Engineering competencies demonstrated:**

- Infrastructure capacity planning
- Virtualization and dependency management
- Host security assessment
- Windows Firewall and network troubleshooting
- SSH public-key authentication and least-privilege access
- Secure SFTP transfers
- SHA256 integrity verification
- Snapshot preservation and rollback planning
- Post-migration acceptance testing

**Results:**

- Three virtual machines successfully migrated.
- All five Control snapshots preserved.
- All three servers successfully operated concurrently.
- Original source VMs retained for rollback.
- Temporary migration access closed after validation.

**Technical documentation:**

- [Change Window 1 — Migration Readiness](docs/project-2a-remediation/change-window-1-migration-readiness.md)
- [Change Window 2 — Migration Execution and Validation](docs/project-2a-remediation/change-window-2-migration-execution.md)

**Outstanding risk:** Additional Windows host security
hardening remains deferred. Environment restricted to lab use.


