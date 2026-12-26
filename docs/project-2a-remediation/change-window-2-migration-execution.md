# Project 2A Remediation — Change Window 2: Migration Execution and Validation
**Previous change window:** [Change Window 1 — Migration Readiness](change-window-1-migration-readiness.md)

**Completed:** December 25, 2026  
**Environment:** Personal infrastructure lab  
**Outcome:** Three Linux virtual machines migrated from a Windows laptop to a desktop virtualization host, validated individually, and started concurrently.

## 1. Objective and scope

Move an existing Ubuntu Server lab to a higher-capacity physical host without rebuilding its virtual machines or losing its historical recovery points. Retain the laptop as an administration workstation and keep the original source VMs powered off as rollback copies.

Migration success was defined by preservation of VM configurations and identities, verification of the transferred files, successful operating-system boots, expected storage and network configuration, and closure of temporary migration access.

This was a lab migration, not a production security certification. Inter-VM private networking and subsequent infrastructure automation are outside the scope of this change.

## 2. Architecture

```mermaid
flowchart LR
    subgraph SRC["Before: laptop"]
        A["Administration and Git"]
        B["Control · Stable · Canary"]
    end
    subgraph DST["After: desktop virtualization host"]
        C["Control"]
        D["Stable"]
        E["Canary"]
    end
    B -->|"One-time restricted SSH/SFTP transfer"| DST
    A -.->|"Future administration"| DST
```

The source laptop had approximately 16 GB of RAM. The destination desktop had an AMD Ryzen 7 3700X (8 cores, 16 logical processors), approximately 31.89 GiB usable RAM, and approximately 603.62 GiB of free system-drive storage before migration.

Oracle VirtualBox was upgraded on the destination and a disposable VM launch test was performed before moving the existing guests. The source used VirtualBox 7.2.22 and the destination used 7.2.24.

### VM inventory

| VM | vCPUs | Provisioned RAM | Virtual disk capacity | Original folder footprint | Snapshots |
|---|---:|---:|---:|---:|---:|
| control | 2 | 2 GiB | 25 GiB | 12.23 GiB | 5 |
| stable | 2 | 2 GiB | 25 GiB | 7.11 GiB | 0 |
| canary | 2 | 2 GiB | 25 GiB | 9.10 GiB | 0 |
| **Total** | **6** | **6 GiB** | **75 GiB** | **28.44 GiB** | **5** |

All VMs used EFI firmware and ordinary NAT on the first network adapter. The second adapter remained disabled during this change. The original folder footprint is an inventory measurement, not a network-transfer byte count: unused Canary installation artifacts and historical logs were excluded from its transfer.

## 3. Readiness and risk assessment

Before execution, I inventoried:

- CPU, physical memory, available storage and virtualization support.
- VirtualBox version, registered VMs, attached virtual media, VM UUIDs and MAC addresses.
- Powered-off source state, snapshot inventory and virtual disk dependencies.
- Host firewall state, SSH availability and destination staging capacity.

I verified the VirtualBox installer against its expected SHA256 checksum and checked the Authenticode publisher signature. A disposable VM successfully started the virtual firmware; its lack of an operating system was expected.

A separate Windows Memory Integrity investigation showed that virtualization-based security was running, while HVCI was not enabled. The compatibility scanner reported a UEFI memory attributes requirement and passed its incompatible-driver scan. Further firmware and host-hardening work was deferred. This is an open security limitation; a successful migration does not establish that the destination is a trusted production host.

## 4. Secure migration channel

A dedicated standard Windows account was configured on the destination for the transfer. It did not require administrative privileges.

The migration used:

- OpenSSH Server on the desktop and an SSH client on the laptop.
- A dedicated, passphrase-protected Ed25519 client key.
- Server host-key verification using a dedicated known-hosts file.
- A firewall rule scoped to the laptop's private IP, destination interface and TCP port 22.
- Public-key-only authentication and restrictions on login and forwarding.
- A dedicated staging directory, with access restricted to the lab account and administrative/system identities.

An unsuccessful ICMP ping did not establish that the hosts were disconnected. TCP connectivity testing confirmed whether the actual migration port was reachable. A small SFTP test file was transferred, and its source and destination SHA256 hashes matched.

The private client key remained on the laptop. The destination held its corresponding authorized public key. The default broad OpenSSH inbound firewall rule remained disabled.

## 5. Migration execution

### Phase A — Freeze and inventory

All three source VMs were powered off. A source manifest recorded VM names, relative file paths, sizes and SHA256 hashes for 38 files. Original VMs were retained for rollback.

### Phase B — Migrate Stable first

Stable was selected as the first workload because it had no snapshots and the smallest original folder footprint. Eight files were transferred to the desktop staging directory and verified against the source manifest.

The verified staging files were copied into the permanent VirtualBox directory, file sizes were checked and the existing VM configuration was registered. The permanent Stable copy was not independently rehashed after that local copy. Stable subsequently booted successfully.

### Phase C — Migrate Control with its snapshot chain

Eighteen files were transferred, including Control's base disk, five differencing disks, EFI state, configuration and historical logs. The permanent destination copy matched the source manifest fingerprint.

The registered VM retained all five historical snapshots:

1. control-pre-boot-test
2. control-pre-troubleshooting
3. control-pre-resource-test
4. control-operational-baseline-pending
5. pre-project-2a (current snapshot)

The current differencing disk remained attached to the correct VM. The copied server booted successfully. Individual restore operations against historical snapshots were not performed; the snapshot list and working active disk chain were verified.

Before transferring Control, a separate GitHub authentication key associated with the lab VM was identified during a credential review, and revocation of that key was selected as the mitigation. Confirm revocation in the private change record; do not publish key fingerprints or private credential material. GitHub administration is intended to remain on the laptop.

### Phase D — Migrate Canary selectively

Canary's configuration contained a residual reference to unattended-installation media. Because unattended-installation artifacts can contain credentials, the source configuration was backed up and the unused DVD media registration was removed without deleting its files.

The updated configuration was checked to ensure it no longer referenced the unattended media. Only `canary.vbox`, `canary.nvram` and `canary.vdi` were transferred. The three permanent destination files matched their fresh source SHA256 hashes.

Historical logs, old configuration backups and unattended-installation artifacts were retained on the laptop rather than transferred. Canary booted successfully after registration.

## 6. Representative commands

The following are sanitized examples of commands used during the project, not an unattended execution script. Host addresses, key paths and exact registry details are kept in private evidence.

### Windows host discovery and verification

```powershell
Get-CimInstance Win32_ComputerSystem
Get-CimInstance Win32_Processor
Get-Volume -DriveLetter C
Get-FileHash -Path $Installer -Algorithm SHA256
Get-AuthenticodeSignature $Installer
```

### VirtualBox inventory

```powershell
$VBox = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBox list vms
& $VBox list runningvms
& $VBox list hdds
& $VBox showvminfo "control" --machinereadable
& $VBox snapshot "control" list
```

### Integrity and registration

```powershell
Get-FileHash -Path $File -Algorithm SHA256
& $VBox registervm "$HOME\VirtualBox VMs\control\control.vbox"
& $VBox startvm "control" --type gui
```

The recursive transfer used SFTP for Stable and Control; Canary used individual file transfers. The integrity manifest captured filename, file length and SHA256 values, and Control's sorted records were fingerprinted together to compare the complete transferred set.

### Linux post-migration checks

```bash
hostnamectl
uptime
ip -br address
ip route
lsblk
df -h /
systemctl --failed --no-pager
systemctl is-active ssh.socket
sudo ss -ltnp 'sport = :22'
```

## 7. Acceptance results

| Acceptance criterion | control | stable | canary |
|---|---|---|---|
| Required files transferred | Pass | Pass | Pass |
| Integrity comparison | Pass — permanent copy | Pass — staging copy | Pass — permanent copy |
| VM registration and successful guest boot | Pass | Pass | Pass |
| NAT interface and routing observed | Pass | Pass | Pass |
| Root filesystem accessible | Pass | Pass | Pass |
| Failed systemd units | 0 | 0 | 0 |
| Expected port 22 behavior | No listener | SSH socket listening | SSH socket listening |
| Historical snapshot inventory | 5 preserved | N/A | N/A |

The final desktop acceptance check showed all three project VMs running simultaneously. The laptop was confirmed to have no running VMs. The temporary migration SSH service was stopped, both the migration-specific and default OpenSSH inbound rules were disabled, and all Windows Firewall profiles were enabled.

The private lab network was intentionally not configured as part of the migration. Because each guest used ordinary NAT, identical guest NAT addresses were not treated as a duplicate address on a shared internal subnet.

## 8. Rollback and ongoing controls

The original laptop VMs remain available, powered off. If a destination VM fails and cannot be recovered, shut down the destination instance before returning to its original source instance. Do not operate two copies of the same VM identity simultaneously.

Do not synchronize potentially compromised destination changes back into the trusted recovery copy. Retain the private checksum records and migration evidence until the lab change has been accepted. Access the desktop only through deliberately scoped administration paths when needed.

Further host hardening remains deferred. Do not use the lab to hold active work credentials, sensitive production information or secrets reused in personal accounts.

## 9. Lessons learned

- Reachability is protocol-specific: a blocked ping does not prove a TCP service is unreachable.
- Transport encryption and file integrity verification address different risks.
- Least-privilege access limits the impact of administrative and transfer sessions.
- VM configuration, firmware state and virtual disk dependencies must be considered together.
- A registered VM and a successfully booting guest are separate acceptance milestones.
- An inactive SSH service does not mean port 22 is closed when systemd socket activation is in use.
- Historical snapshots can contain credentials and old machine states; removing a current file alone does not sanitize historical images.
- A migration is not complete until access is closed, recovery options are retained and results are recorded.

## 10. Next steps

- Project 2B.1: configure dual network adapters for the three VMs.
- Project 2B.2: configure the private internal network and static IP addresses.
- Validate inter-VM connectivity and network isolation.
- Complete the deferred host-hardening decision separately from lab networking.

## Evidence handling

Keep raw manifests, VM files, disk images, private keys, unattended-installation files, private host identifiers, network screenshots, authentication logs and sensitive security records outside the public repository. Publish only sanitized screenshots or summaries if needed to support the acceptance results. Record exact evidence and credential-revocation confirmation in the private change record.
