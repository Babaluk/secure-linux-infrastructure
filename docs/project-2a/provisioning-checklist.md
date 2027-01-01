# Secure Linux Server Provisioning Runbook

## Purpose

Establish a repeatable, secure, and auditable process
for provisioning Linux virtual machines.

This runbook reduces configuration drift, prevents
duplicate server identities, and establishes acceptance
criteria before a server enters operational use.

## 1. Preflight Checks

- [ ] Verify host operating system and hypervisor version.
- [ ] Verify CPU virtualization support.
- [ ] Measure available physical memory.
- [ ] Measure available storage capacity.
- [ ] Calculate required guest resource allocations.
- [ ] Confirm adequate host resource headroom.
- [ ] Obtain installation media from an approved source.
- [ ] Verify publisher signing-key identity.
- [ ] Verify the checksum manifest signature.
- [ ] Calculate and compare the ISO SHA-256 checksum.
- [ ] Create recovery snapshots for existing infrastructure.
- [ ] Define the implementation scope and rollback plan.

Acceptance criteria: PASS before provisioning begins.

## 2. Standard Build Configuration

| Configuration | Approved Lab Standard |
|---|---|
| Operating System | Ubuntu Server 26.04.1 LTS |
| Architecture | AMD64 |
| Virtual CPUs | 2 |
| RAM | 2048 MiB |
| Virtual Disk | 25 GiB |
| Disk Format | Dynamically allocated VDI |
| Firmware | EFI |
| Adapter 1 | NAT |
| Adapter 2 | Disabled until private network deployment |
| SSH | Role-dependent |
| Administrative Account | Non-root account with sudo |

- [ ] Assign a unique virtual machine name.
- [ ] Apply approved CPU and memory allocations.
- [ ] Configure the approved virtual disk.
- [ ] Configure firmware and boot order.
- [ ] Configure the approved network adapter.
- [ ] Attach verified installation media.
- [ ] Record any approved deviations from the standard.

Acceptance criteria: No unexplained configuration drift.

## 3. Operating System Installation

- [ ] Boot from verified installation media.
- [ ] Complete Linux installation.
- [ ] Configure a unique hostname.
- [ ] Configure an administrative user.
- [ ] Apply role-appropriate storage configuration.
- [ ] Configure networking.
- [ ] Install role-required software packages.
- [ ] Apply approved operating system updates.
- [ ] Remove installation media.
- [ ] Reboot and confirm successful disk-based startup.
- [ ] Confirm administrative login.

For existing servers, preserve the approved baseline
instead of reinstalling or modifying it unnecessarily.

## 4. Identity and Operational Acceptance

### Identity Verification

- [ ] Confirm unique virtual machine UUID.
- [ ] Confirm unique guest hostname.
- [ ] Confirm unique guest machine ID.
- [ ] Confirm unique network adapter MAC address.
- [ ] Confirm unique SSH host fingerprints, where present.
- [ ] Compare identifiers against the existing server inventory.

### System Health

- [ ] Verify successful boot.
- [ ] Verify expected operating system release.
- [ ] Verify CPU allocation.
- [ ] Verify available memory.
- [ ] Verify block devices and filesystems.
- [ ] Verify available filesystem capacity.
- [ ] Confirm required network interfaces are operational.
- [ ] Verify routing configuration.
- [ ] Confirm no unexpected failed systemd units.

### SSH Validation

For servers requiring inbound SSH:

- [ ] Verify OpenSSH Server is installed.
- [ ] Validate SSH daemon configuration.
- [ ] Verify the SSH service or socket is active.
- [ ] Verify the expected listening port.
- [ ] Validate authorized authentication.
- [ ] Verify connectivity from an approved client.
- [ ] Confirm firewall rules match the intended access scope.

For administration-only clients:

- [ ] Verify OpenSSH Client is installed.
- [ ] Confirm unnecessary inbound SSH is not enabled.

Acceptance criteria: All applicable checks pass.

## 5. Failure Handling and Rollback

Stop provisioning or acceptance if any of the following
conditions are observed:

- Installation media checksum mismatch.
- Unverified or invalid installation media signature.
- Unexpected boot failure.
- Duplicate server identities.
- Insufficient compute or storage capacity.
- Missing or inaccessible storage dependencies.
- Unexpected failed services.
- Unauthorized network exposure.
- Unexplained configuration drift.

### Recovery Procedure

1. Stop the affected operation.
2. Preserve evidence of the failure.
3. Identify the affected infrastructure layer.
4. Determine the root cause.
5. Correct the responsible configuration.
6. Restore an approved snapshot if necessary.
7. Rebuild only when recovery cannot safely resolve the issue.
8. Repeat the failed acceptance tests.
9. Document the incident and resolution.

Do not delete recovery snapshots or source data before
successful acceptance and authorization.

## 6. Progressive Troubleshooting Hints

### Level 1 — Observe

Identify the symptom and determine whether it affects
boot, compute, storage, networking, identity, or services.

### Level 2 — Investigate

Use appropriate diagnostic commands:

    hostnamectl
    uptime
    nproc
    free -h
    lsblk
    df -h
    ip -br address
    ip route
    systemctl --failed --no-pager

### Level 3 — Investigate Service Configuration

    dpkg -l openssh-client openssh-server
    systemctl status ssh.socket
    systemctl status ssh.service
    sudo /usr/sbin/sshd -t
    sudo ss -ltnp
    journalctl -xe

Run SSH server checks only when the server's assigned
role requires OpenSSH Server.

### Level 4 — Identity Verification

    hostnamectl --static
    sha256sum /etc/machine-id
    ip -br link
    ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

Compare identity evidence privately.

### Level 5 — Hypervisor Investigation

From the Windows compute host, use PowerShell:

    $VBox = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"

    & $VBox list vms
    & $VBox list runningvms
    & $VBox showvminfo "control"
    & $VBox snapshot "control" list
    & $VBox list hdds

Substitute the affected virtual machine name as required.

Investigate one infrastructure layer at a time.
Avoid making multiple uncontrolled changes.

## 7. Evidence Handling and Change Documentation

- [ ] Capture host resource measurements.
- [ ] Capture installation media verification results.
- [ ] Record virtual machine configurations.
- [ ] Record guest identity comparison results.
- [ ] Record service and network validation results.
- [ ] Record failures and corrective actions.
- [ ] Retain raw evidence in protected local storage.
- [ ] Sanitize documentation before publication.
- [ ] Exclude private keys, passwords, and credentials.
- [ ] Exclude raw machine identifiers and sensitive host paths.
- [ ] Review staged Git changes.
- [ ] Commit approved documentation.
- [ ] Push to the authorized remote repository.
- [ ] Confirm a clean working tree.

## Final Acceptance Gate

Classify the server as one of the following:

- READY: All applicable acceptance criteria passed.
- BLOCKED: One or more mandatory controls failed.
- PARTIALLY COMPLETE: Validation remains unfinished.

Server:

Verification date:

Engineer:

Outstanding issues:

Acceptance decision:

Approval: