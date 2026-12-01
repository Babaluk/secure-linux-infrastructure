# Project 2 Infrastructure Handoff

## 1. Purpose

This document establishes the verified Project 1 starting state and defines the planned architecture for Project 2. All future infrastructure components remain uncreated until explicitly deployed and validated.

## 2. Current Server Configuration

| Component | Configuration |
|---|---|
| Hostname | control |
| Operating System | Ubuntu Server 26.04.1 LTS installation media |
| Architecture | x86-64 |
| Hypervisor | Oracle VirtualBox 7.2.12 |
| Virtual CPUs | 2 |
| Memory | 2048 MB |
| Storage | 25 GB dynamically allocated VDI |
| Firmware | EFI |
| Administrative Account | infraadmin |
| Administrative Access | sudo |

## 3. Current Network Configuration

- Adapter 1 uses ordinary NAT.
- IPv4 addressing is assigned through DHCP.
- The observed IPv4 address is 10.0.2.15/24.
- The default gateway is 10.0.2.2.
- Outbound connectivity and DNS resolution are operational.
- Adapter 2 is disabled and is not present as an active guest network interface.
- The infra-lab Internal Network has not been created.
- Stable and Canary servers have not been created.

## 4. Project 1 Operational Readiness

- Installation media integrity and signature verified.
- Operating system installed and updated.
- Network connectivity verified following controlled failures.
- DNS resolver restored to its working configuration.
- Zero failed systemd units observed during final validation.
- Listening network sockets inspected.
- Troubleshooting incidents documented.
- Recovery snapshots available.

## 5. Project 2 Planned Architecture

Project 2 will expand the environment into a three-server infrastructure lab consisting of control, stable, and canary.

Adapter 1 will retain ordinary NAT with DHCP for outbound connectivity, package management, and repository access.

Adapter 2 will use a VirtualBox Internal Network named infra-lab for isolated server-to-server communication.

The private network will use static IPv4 addressing without introducing a default gateway or DNS route.

## 6. Planned Private Network Addressing

| Server | Planned Address | Deployment Status |
|---|---|---|
| control | 10.10.10.10/24 | Server deployed; private interface not configured |
| stable | 10.10.10.20/24 | Planned, not created |
| canary | 10.10.10.30/24 | Planned, not created |

Private network subnet: 10.10.10.0/24

## 7. Planned Server Responsibilities

- Control: Central infrastructure administration and future automation.
- Stable: Reference server for validated infrastructure configurations.
- Canary: Controlled testing of infrastructure changes before wider deployment.

## 8. Security and Routing Requirements

- Preserve ordinary NAT on Adapter 1.
- Do not substitute bridged networking.
- Keep private infrastructure communication separate from outbound connectivity.
- Do not configure a default gateway on Adapter 2.
- Do not configure a DNS route on Adapter 2.
- Verify network isolation before introducing additional workloads.
- Preserve recovery points before significant infrastructure changes.
- Keep credentials and private keys outside the public repository.

## 9. Project 2 Acceptance Criteria

- All three servers are provisioned and operational.
- Ordinary NAT connectivity remains functional.
- Each server has a unique static private IPv4 address.
- Private server-to-server communication is verified.
- Routing remains predictable.
- Network isolation is tested and documented.
- Infrastructure changes are validated against the Project 1 baseline.

## 10. Supporting Documentation

- README.md
- docs/architecture.md
- docs/control-baseline.md
- docs/troubleshooting-journal.md
- evidence/control-network.txt

Project 2 must begin from the verified Project 1 operational baseline. Planned infrastructure must not be represented as deployed until implementation and validation are complete.

## Resource Recovery and Project 2 Readiness

- Base memory restored to 2048 MB.
- Processor allocation remains at 2 vCPUs.
- Virtual storage remains a 25 GB dynamically allocated VDI.
- EFI firmware configuration remains unchanged.
- Adapter 1 remains attached to ordinary NAT.
- Adapter 2 remains disabled.
- The infra-lab Internal Network has not yet been created.
- Resource under-allocation was investigated and successfully recovered using snapshot restoration.
- Guest memory and service health were verified following recovery.

### Recovery Snapshots

- control-pre-boot-test: Preserved.
- control-pre-troubleshooting: Preserved.
- control-pre-resource-test: Preserved.
- control-operational-baseline: Pending final certification.

### Project 2 Starting Conditions

Preserve the existing control server, Git repository, SSH credentials, verified Ubuntu installation media, and recovery snapshots.

The stable and canary servers will be provisioned during Project 2.

The independent knowledge assessment remains pending. The assisted study guide is available for future review.
