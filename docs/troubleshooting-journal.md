# Troubleshooting Journal

## Exercise 1: Missing Boot Media

- **Symptom:** EFI displayed "No bootable option or device was found.
- **Hypotheses:** Firmware initialization failure, missing cirtual hard disk, blank cirtual disk, or missing installation media.
- **Evidence:** The UEFI Boot Manager recognized the virtual hard disk and displayed IPv4 and IPv5 PXE boot options. VirtualBox Storage settings confirmed that control.vdi was attached to the SATA controller and the optical drive was empty.
- **Root cause:** The virtual hard disk contained no installed operating system, and the optical drive contained no bootable installation media
- **Recovery:** Attached the verified Ubuntu server ISO to the existing optical drive while control was powered off.
- **Validation:** GNU GRUB loaded successfully, followed by the interactive Ubuntu Server installer.
- **Security consideration:** Verified the ISO using SHA-256 checksums, GPG signature verification, and Canonicals's signing-key fingerprint before installation.
- **Enterprise lesson:** Firmware,storage, and operating system failures must be investigated seperately to avoid unnceccesary or destructive config changes
.
-**Safe Reproduction:** Created a recovery snapshot before stating the VM with a blnk virtual disk and an empty optical drive.
-**Elminiated alternatives**: The firmware recognized the attached virtual hard disk, reudcing the likelihood of a missig disk attachment. The successul installer boot after attaching the verified ISO confirmed the missing boot meida as the cause.
## Exercise 2: Disconnected Adapter 1

- **Symptom:** The enp0s3 interface reported DOWN, no DHCP address was assigned, the routing table was empty, the gateway was unreachable, and DNS resolution failed.
- **Hypotheses:** Disconnected network link, DHCP assignment failure, missing routing configuration, or DNS resolver failure. 
- **Evidence:** Used ip -brief address, ip route show, resolvectl status, ping, resolvectl query, and ip link show enp0s3. The interface reported NO-CARRIER despite being administratively enabled.
- **Eliminated alternatives:** Independent DHCP, routing, and DNS failures could not explain the missing network carrier. These symptoms were consistent with a lower-level network connection failure.
- **Root cause:** Adapter 1 was changed from NAT to Not attached, leaving the virtual network card without a usable connection.
- **Recovery:** Restore Adapter 1 to ordinary NAT while keeping Adapter 2 disabled.
- **Validation:** Confirm restored DHCP addressing, default route, successful gateway replies, and successful DNS resolution.
- **Security consideration:** Bridged networking was avoided because it could exposed the VM directly to the pjysical LAn and would change the approved netowrk architecture.
- **Enterprise lesson:** Troubleshooting should start with the network link before investigating DHCP, routing and DNS. Repair the root cause rather than its downstream symptoms
-**Safe Reproduction:** Preserved a healthy recovery snapshot, powered off the VM, and changed Adapter 1 from NAT to Not attached while keeping Adapter 2.
.
## Exercise 3: Bad DNS with Working IP Connectivity

- **Symptom:** The NAT gateway remained reachable wit three packets transmitted, three received, and 0% packet loss. However, the DNS query for ubuntu.com failed with a connection timeout.
- **Hypotheses:** Network interface failure, routing failure, or incorrect DNS resolver configuration.
- **Evidence:** The gateway ping succeeded while resolvectl status enp0s3 identified 203.0.113.1 as the configured DNS server. The hostname query failed with a connection timeout.
- **Eliminated alternatives:** The successful gateway ping demonstrated that the interface and local network path remained operational. The evidence supported a resolver problem rather than a disconnected network adapter.
- **Root cause:** A temporary per-link DNS override assigned 203.0.113.1, a documentation-range address that did not provide a usable DNS response.
- **Recovery:** Removed the temporary DNS override using sudo resolvectl reveert enp0s3.
- **Validation:** The original DNS resolver configuration returned, The query for ubuntu.com successfully returned thre IPv4  and three IPv6 addresses. The response was acquired from the network in 104.1 milliseconds.
- **Security consideration:** A temporary runtime override was used instead of modifying persistent netywork configuration, reduing the risk of unintedned configuration changes.
- **Enterprise lesson:** IP reachabilty and DNS resolution must be tested independently. Successful gateway connectivfity does not gurantee successful name resolution. Configuration validatyion and functional validation are both necessary to confirm recovery.
- **Safe reproduction:** Confirmed the healthy network baseline and recovery snapshot before temoporarily assigning 203.0.113.1 as the per-link DNS resolver using resolvectl. No persistent network configuration was modified. 
.

## Exercise 4: Memory Under-Allocation

- **Symptom:** The control server operated below its approved memory allocation. The server successfully booted and allowed authentication without noticeable performance degradation.

- **Safe reproduction:** Created the control-pre-resource-test recovery snapshot before reducing the virtual machine's base memory from 2048 MB to 1024 MB. CPU, storage, firmware, and networking configurations remained unchanged.

- **Hypotheses:** Insufficient memory allocation, excessive resource consumption, CPU bottlenecks, storage problems, or failed system services.

- **Progressive hints used:** Compared guest-visible memory with the original operational baseline and the VirtualBox memory configuration. Used guided assistance to interpret memory availability and swap utilization.

- **Evidence:** The free -m command reported 937 MiB of total guest-visible memory, 189 MiB used, 503 MiB free, 265 MiB of buffer/cache, and 747 MiB available. Swap usage remained at 0 MiB. The top command was used to inspect live resource consumption. The systemctl --failed --no-pager command reported zero failed units.

- **Eliminated alternatives:** No service failures, active swapping, memory exhaustion, or noticeable performance degradation were observed. The evidence did not establish a CPU or storage fault.

- **Root cause:** The VirtualBox base-memory allocation was deliberately reduced from 2048 MB to 1024 MB, placing the server below its approved operational baseline.

- **Impact:** Available memory decreased from 1438 MiB to 747 MiB, representing an approximately 48.1% reduction in available memory. The minimal workload continued operating without observable disruption.

- **Recovery:** Gracefully powered off the control server and restored the control-pre-resource-test snapshot.

- **Validation:** Confirmed that the original memory allocation was restored and checked guest-visible memory and systemd service health. Recovery evidence was captured separately.

- **Security consideration:** Availability is a component of infrastructure security. The experiment was restricted to the disposable control VM without modifying Windows host settings or unrelated virtual machines.

- **Enterprise application:** Resource under-allocation does not necessarily cause an immediate outage. Establishing resource baselines and monitoring available capacity helps engineers identify configuration drift and reduced resource headroom before production workloads are affected.
