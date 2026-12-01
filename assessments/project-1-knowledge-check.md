# Project 1 Knowledge Check

## Objective

Review the infrastructure engineering, Linux administration, networking, security, troubleshooting, and version-control concepts demonstrated throughout Project 1.

## Question 1: Hypervisor Resource Allocation

Why were two virtual CPUs and 2048 MB of RAM allocated to the control server? Which host resource checks support this allocation, and what symptoms might indicate insufficient resources?

**Answer:**

The allocation provides sufficient resources for a minimal Ubuntu Server while preserving CPU and memory capacity for the Windows host. The host audit identified eight logical processors, 16 GB of installed RAM, and approximately 4.43 GB of available memory after optimization.

Insufficient resources can cause slow authentication, delayed command execution, increased swap activity, memory pressure, or failed processes.

**Verification and evidence:**

- Commands: lscpu, free -m, top.
- During the controlled resource test, reducing allocated RAM from 2048 MB to 1024 MB decreased guest-visible memory from 1623 MiB to 937 MiB.
- Available memory decreased from 1438 MiB to 747 MiB.
- No noticeable slowdown, swap usage, or failed units were observed.

## Question 2: Dynamic Virtual Disk

What is the difference between a dynamically allocated VDI and a fixed-size virtual disk? Does a 25 GB dynamically allocated VDI immediately consume 25 GB of physical storage?

**Answer:**

A dynamically allocated virtual disk consumes physical storage as data is written to it, growing toward its configured maximum capacity. A fixed-size virtual disk reserves its configured storage capacity when created.

The 25 GB dynamically allocated VDI does not immediately consume 25 GB of Windows host storage.

Deleting files inside the guest does not necessarily reduce the physical VDI file size automatically.

**Verification and evidence:**

- Commands: lsblk, df -h, VBoxManage showmediuminfo.
- VirtualBox confirmed a dynamically allocated 25 GB VDI.
- Linux reported the virtual disk and its installed filesystems.

## Question 3: EFI Boot Process

Why did the control server initially report that no bootable device was available? How would you distinguish a firmware problem from a missing installation medium or an empty virtual disk?

**Answer:**

The EFI firmware could not locate bootable operating-system code because the virtual hard disk was empty and the optical drive did not contain installation media.

The firmware was operational because it successfully started and displayed the boot manager. The virtual hard disk was recognized, but it did not contain an installed operating system.

Attaching the verified Ubuntu ISO allowed EFI to launch the interactive installer.

**Verification and evidence:**

- Inspected VirtualBox storage configuration and EFI boot options.
- Observed the message: No bootable option or device was found.
- Successfully launched the Ubuntu installer after attaching the verified ISO.

## Question 4: Software Integrity and Authenticity

What is the difference between SHA-256 checksum verification and GPG signature verification? Why should both be performed before installing an operating system?

**Answer:**

SHA-256 checksum verification determines whether a downloaded file matches an expected cryptographic hash. It helps detect corruption or modification.

GPG signature verification confirms that the checksum information was signed by the holder of the corresponding private signing key.

Both checks are necessary because a malicious party could replace an installation file and provide a matching fraudulent checksum. Verifying the signature and signing-key identity establishes trust in the expected checksum.

**Verification and evidence:**

- Used PowerShell Get-FileHash to calculate the ISO checksum.
- Verified the GPG signature associated with SHA256SUMS.
- Confirmed that the observed ISO checksum matched the expected checksum.

## Question 5: Establishing Trust

Why is verifying the signing-key fingerprint important? What does a good GPG signature with an untrusted-key warning mean?

**Answer:**

A fingerprint identifies a cryptographic key. Comparing the complete fingerprint against an independently trusted source helps confirm that the imported key belongs to the intended signing authority.

A good signature means that the signature is cryptographically valid for the corresponding public key.

An untrusted-key warning means that the local GnuPG trust database has not established sufficient certification or trust in that key's claimed identity. It does not automatically mean that the signature is invalid.

**Verification and evidence:**

- Compared the Ubuntu CD Image Signing Key fingerprint against the trusted reference.
- Observed a good GPG signature with a local trust warning.
- Confirmed the ISO checksum before installation.

## Question 6: Virtual Network Architecture

Why does Adapter 1 use ordinary NAT instead of bridged networking? Explain the purpose of the future Adapter 2 Internal Network and why it should not introduce another default gateway or DNS route.

**Answer:**

Ordinary NAT allows the virtual machine to initiate outbound network connections without directly joining the physical LAN as a separate network device.

Bridged networking would place the virtual machine directly on the physical network and could increase its exposure.

The future Adapter 2 Internal Network will allow control, stable, and canary to communicate through a separate private network.

Adapter 2 should not introduce another default gateway or DNS route because Adapter 1 is intended to remain the primary path for outbound connectivity and DNS resolution.

**Verification and evidence:**

- Commands: ip -brief address, ip route show, resolvectl status.
- Adapter 1 obtained its IPv4 address through DHCP.
- The default gateway was 10.0.2.2.
- Adapter 2 remained disabled throughout Project 1.
- The infra-lab Internal Network remains planned.

## Question 7: DHCP and Routing

What information does DHCP provide to the control server? Explain the purpose of the /24 network prefix, the default gateway, and the routing table. Which commands would you use to verify each component?

**Answer:**

DHCP can automatically provide an IP address, subnet prefix, default gateway, DNS servers, and other network configuration information.

A /24 prefix means that the first 24 bits of an IPv4 address identify the network. Its subnet mask is 255.255.255.0.

The default gateway provides a path to destinations that do not match a more specific route.

The routing table determines which network interface and next hop should be used to reach a destination.

**Verification and evidence:**

- ip -brief address: Displays interface state and assigned addresses.
- ip route show: Displays IPv4 routes and the default gateway.
- resolvectl status: Displays DNS configuration.
- ping -c 3 10.0.2.2: Tests gateway reachability.

The control server received 10.0.2.15/24 through ordinary NAT, with a default gateway of 10.0.2.2.

## Question 8: DNS Troubleshooting

A Linux server can successfully ping its default gateway but cannot resolve ubuntu.com. Describe your investigation order, the commands you would use, and how you would distinguish a DNS configuration problem from a network connectivity problem.

**Answer:**

The investigation should begin with the network interface, followed by IP addressing, routing, gateway reachability, DNS configuration, and hostname resolution.

A successful gateway ping confirms that the local network path to the gateway is working. It does not independently prove that all external network connectivity is working.

The DNS configuration must then be inspected to identify incorrect or unreachable resolvers.

During Project 1, the temporary DNS override assigned 203.0.113.1 to enp0s3. Gateway connectivity remained operational, but hostname resolution timed out.

Removing the temporary override restored successful DNS resolution.

**Verification and evidence:**

- ip -brief address
- ip route show
- ping -c 3 10.0.2.2
- resolvectl status enp0s3
- resolvectl query ubuntu.com

Recovery command:

sudo resolvectl revert enp0s3

The recovered DNS query returned IPv4 and IPv6 addresses successfully.

## Question 9: Services and Network Sockets

What is the difference between a running service and a listening network socket? Explain how systemctl and ss can be used to evaluate system health and network exposure. Why is an unnecessary listening service a security concern?

**Answer:**

A service is a managed system process or workload that performs a particular function. A listening network socket allows a process to receive network connections or traffic.

A running service does not necessarily expose a network port.

Systemctl can inspect managed units, their operational state, and failures. The ss command can identify network sockets, local addresses, ports, protocols, and associated processes.

Unnecessary listening services can increase the system's attack surface by providing additional endpoints that might contain vulnerabilities or allow unauthorized access.

**Verification and evidence:**

- systemctl list-units --type=service --state=running --no-pager
- systemctl --failed --no-pager
- sudo ss -tulpn

The original baseline recorded 17 running services and zero failed units.

Expected sockets included DNS on port 53, DHCP client communication on port 68, and local chronyd management on port 323.

No inbound SSH listener on port 22 was observed.

## Question 10: Git and Secure Repository Publication

Explain the difference between the Git working tree, staging area, local commit history, and remote repository. Why must sensitive information be removed before committing, and how does SSH public-key authentication support secure GitHub access?

**Answer:**

The working tree contains the files currently being created or modified.

The staging area contains the selected file contents prepared for the next commit.

A commit records a version of the staged content in local Git history.

A remote repository stores published Git history on another system, such as GitHub.

Sensitive information must be removed before committing because deleting it from the current file does not necessarily remove it from previous commits.

SSH uses asymmetric cryptography. The private key remains protected on the local system, while the public key is registered with GitHub.

GitHub verifies possession of the corresponding private key without requiring the private key to be transmitted.

The remote host fingerprint should also be independently verified before trusting a new SSH connection.

**Verification and evidence:**

- git status
- git add
- git diff --staged
- git commit
- git log --oneline --decorate
- ssh-keygen -lf ~/.ssh/id_ed25519.pub
- ssh -T git@github.com
- git push -u origin main

The portfolio was successfully published using SSH authentication.

An initial authentication failure was diagnosed by comparing the local public-key fingerprint with the fingerprint registered on GitHub. Correcting the mismatched public key resolved authentication.


