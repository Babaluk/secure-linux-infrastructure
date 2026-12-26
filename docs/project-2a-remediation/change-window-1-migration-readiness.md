
# Project 2A Remediation: Change Window 1

## Migration Readiness Decision

**Initial Gate Status:** BLOCKED

**Final Readiness Status:** GO — Lab Use Only

**Closeout Date:** December 25, 2026

The migration was initially blocked because destination capacity,
remote administration, source dependencies, and transfer integrity
had not been fully verified.

Functional migration readiness was subsequently established.
Additional Windows host security remediation remains deferred.

This closeout records the completed readiness work retrospectively.
It is not a production security certification.

## 1. Purpose

Prepare the migration of three existing Ubuntu Server virtual
machines from the laptop to the desktop to resolve host resource
limitations.

## 2. Scope

- Audit the source and destination hosts.
- Establish secure remote administration.
- Inventory virtual machines and their dependencies.
- Validate destination compute and storage capacity.
- Select and test a reliable transfer method.
- Establish a rollback plan.
- Identify and document outstanding security risks.

Actual VM migration is covered in Change Window 2.

## 3. Target Architecture

```mermaid
flowchart TD
    A[Windows Laptop - Administration Workstation]
    B[Windows Desktop - Compute Host]
    C[VirtualBox]
    D[Control VM]
    E[Stable VM]
    F[Canary VM]

    A -->|Restricted SSH and SFTP over Private LAN| B
    B --> C
    C --> D
    C --> E
    C --> F
```

## 4. Administration Workstation

| Component | Status |
|---|---|
| Git | Verified |
| Visual Studio Code | Verified |
| OpenSSH Client | Verified |
| WinGet | Verified |
| GitHub SSH Authentication | Verified |
| Local Repository Clone | Verified |
| Private Evidence Directory | Verified |

Status: PASS

## 5. Destination Host Audit

| Component | Initial Observation | Final Observation |
|---|---|---|
| Operating System | Windows 11 Pro | Windows 11 Pro |
| Architecture | 64-bit | 64-bit |
| CPU | AMD Ryzen 7 3700X | Unchanged |
| Physical Cores | 8 | 8 |
| Logical Processors | 16 | 16 |
| Usable RAM | 31.89 GiB | 31.89 GiB |
| Hardware Virtualization | Enabled | Enabled |
| Second-Level Address Translation | True | True |
| Hypervisor Present | False | True |
| VirtualBox | Pending verification | 7.2.24 verified |

### 5.1 Storage Capacity Remediation

| Metric | Observed Value |
|---|---:|
| Total Storage | 930.56 GiB |
| Free Storage Before Cleanup | 80.70 GiB |
| Free Storage After Cleanup | 651.17 GiB |
| Storage Recovered | 570.47 GiB |
| Free Storage at Final Readiness Assessment | 603.62 GiB |

Unused files were removed to increase destination storage capacity.
Available storage was reassessed after subsequent host preparation.

Status: PASS

### 5.2 VirtualBox Verification

- Destination VirtualBox installation verified.
- Installer SHA256 checksum matched the expected value.
- Authenticode signature was valid.
- Expected Oracle publisher identified.
- A disposable virtual machine successfully started.
- Its expected missing-boot-medium condition was observed.
- Full guest validation was reserved for Change Window 2.

Status: PASS

### 5.3 Host Security Assessment

The following security components were investigated:

- Windows Defender
- Windows Firewall
- Secure Boot
- Firmware virtualization
- Virtualization-Based Security (VBS)
- Hypervisor-Protected Code Integrity (HVCI)

VBS was running, but Memory Integrity remained disabled.
The HVCI compatibility scan passed its incompatible-driver
assessment while reporting a UEFI memory attributes requirement.

Further firmware and host-hardening remediation was deferred.

Engineering Decision:

Proceed with the functional lab migration while acknowledging
the remaining host security risk. Do not treat the destination
as a trusted production environment.

Status: FUNCTIONAL PASS — SECURITY EXCEPTION OPEN

## 6. Secure Remote Administration

### 6.1 LAN Connectivity and Firewall Validation

- Both hosts were connected to the same private LAN.
- Initial ICMP tests failed.
- A temporary, source-restricted ICMP firewall rule was created.
- Controlled ping testing succeeded with zero packet loss.
- The temporary rule was removed.
- Ping timeouts returned following removal.
- Subsequent TCP port 22 testing succeeded through scoped access.

Finding:

ICMP traffic was restricted by firewall policy. A failed ping
did not demonstrate that all network communication was unavailable.

Engineering Decision:

Preserve Windows Firewall protection and permit only the
administration traffic needed for the migration.

Status: PASS

### 6.2 Destination OpenSSH Server

| Component | Initial State | Readiness State |
|---|---|---|
| OpenSSH Server | Not installed | Installed |
| sshd Service | Not detected | Operational |
| TCP Port 22 | Not listening | Verified |
| Default Inbound Rule | Not detected | Disabled |
| Restricted Migration Rule | Not configured | Verified |

The SSH service was operated only during required access windows.

### 6.3 Authentication and Access Control

- Generated a dedicated Ed25519 key pair on the laptop.
- Protected the private key with a passphrase.
- Created a dedicated standard Windows lab account.
- Deployed the corresponding authorized public key.
- Verified server host-key identity.
- Restricted authentication to the approved account and source.
- Disabled password-based SSH authentication.
- Disabled SSH forwarding.
- Verified remote login using public-key authentication.
- Verified a dedicated destination staging directory.

Status: PASS

## 7. Source VM Inventory

| VM | vCPUs | RAM | Disk Capacity | Snapshots |
|---|---:|---:|---:|---:|
| control | 2 | 2 GiB | 25 GiB | 5 |
| stable | 2 | 2 GiB | 25 GiB | 0 |
| canary | 2 | 2 GiB | 25 GiB | 0 |

### 7.1 Dependency Assessment

- All project VMs were powered off before migration.
- VM UUIDs and MAC addresses were inventoried.
- Attached virtual disks were inventoried.
- All required virtual hard disks were contained within their
  respective VM directories.
- Control contained a base disk and five differencing disks.
- No active optical media attachments were detected.
- No host shared folders were configured.
- Stable retained an inactive ISO reference.
- Canary retained an inactive unattended-installation media reference.

No active external storage dependencies were identified.

Residual Risk:

Inactive installation-media references require validation
during the execution change window.

Status: COMPLETE

## 8. Capacity Assessment

### 8.1 Source VM Storage

| VM | Initial Footprint | Final Pre-Migration Footprint |
|---|---:|---:|
| control | 11.95 GiB | 12.23 GiB |
| stable | 7.11 GiB | 7.11 GiB |
| canary | 9.10 GiB | 9.10 GiB |
| Total | 28.16 GiB | 28.44 GiB |

The difference reflects separate inventory measurements.

The combined provisioned virtual disk capacity was 75 GiB.

### 8.2 Destination Storage

- Available capacity at final assessment: 603.62 GiB.
- Original VM folder footprint: 28.44 GiB.
- Additional staging and recovery-copy capacity was available.
- Sufficient storage remained for the planned migration.

Status: PASS

### 8.3 Compute and Memory Assessment

| Resource | Host Capacity | VM Allocation |
|---|---:|---:|
| Physical RAM | 31.89 GiB | 6 GiB |
| Logical Processors | 16 | 6 vCPUs |

Combined VM memory allocation represented approximately
18.81% of usable host RAM.

The vCPU allocation represented 37.5% of the host's logical
processor count. This is an allocation comparison, not a
measurement of CPU utilization.

Engineering Decision:

Retain the existing VM resource allocations to minimize
configuration drift.

Simultaneous operation was reserved for final migration
acceptance in Change Window 2.

Status: PASS

## 9. Transfer Method and Integrity Validation

### 9.1 Selected Transfer Method

SFTP over OpenSSH was selected as the migration transport.

Reasons:

- Encrypted file transmission.
- Public-key authentication.
- Verified server identity.
- Restricted firewall access.
- Support for transferring directories and large virtual disk files.

### 9.2 Transfer Rehearsal

- Created a small test file on the laptop.
- Calculated its SHA256 checksum.
- Uploaded the file using SFTP.
- Calculated its destination SHA256 checksum.
- Confirmed both checksums matched.

Status: PASS

### 9.3 Source Integrity Manifest

A source manifest was generated for the three powered-off VMs.

| VM | Inventoried Files |
|---|---:|
| control | 18 |
| stable | 8 |
| canary | 12 |
| Total | 38 |

The manifest recorded:

- VM name.
- Relative file path.
- File size in bytes.
- SHA256 checksum.

The manifest established the pre-migration integrity baseline.

Canary's final selected transfer set required separate checksum
verification following installation-media remediation.

Status: PASS

## 10. Rollback Plan

- Preserve the original laptop VM files.
- Keep the original VMs registered and powered off.
- Verify destination files before booting migrated VMs.
- Preserve Control's complete snapshot chain.
- Avoid deleting or modifying the source virtual disks.
- Shut down a failed destination VM before returning to its
  original source instance.
- Prevent simultaneous operation of identical source and
  destination VM identities.

Existing desktop RHEL training VMs were outside the migration
scope. Dedicated backups were waived by the infrastructure owner.

## 11. Final Go/No-Go Decision

| Readiness Requirement | Result |
|---|---|
| Source Inventory | PASS |
| Destination Hardware Capacity | PASS |
| Storage Capacity | PASS |
| VirtualBox Compatibility | PASS |
| LAN Connectivity | PASS |
| Restricted SSH Authentication | PASS |
| SFTP Transfer Rehearsal | PASS |
| SHA256 Integrity Rehearsal | PASS |
| Rollback Strategy | PASS |
| Host Security Hardening | DEFERRED |

Final Decision: GO — LAB USE ONLY

Functional migration prerequisites were established.

Outstanding host security limitations remain documented and
must not be interpreted as resolved by a successful migration.

## 12. Engineering Decisions

- Preserve the existing Windows desktop operating system.
- Retain VirtualBox as the hypervisor.
- Preserve existing VM identities and recovery points.
- Use the laptop as the administration workstation.
- Use the desktop as the primary virtualization host.
- Use scoped, temporary migration access.
- Independently verify transferred file integrity.
- Retain raw evidence outside the Git repository.
- Treat migration as remediation within Project 2A.

## Next Change Window

[Change Window 2 — Migration Execution and Validation](change-window-2-migration-execution.md)
