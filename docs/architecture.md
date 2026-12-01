# Infrastructure Architecture

## Current and Planned Infrastructure

The current environment runs on a Windows 11 host using Oracle VirtualBox. Project 1 deploys a single Ubuntu Server named control using ordinary NAT networking.

~~~mermaid
flowchart LR
    Internet[Internet and Ubuntu repositories]
    NAT[VirtualBox ordinary NAT]
    Control[control: Ubuntu Server 26.04.1 LTS]
    Internal[infra-lab Internal Network: Project 2, not created]
    Stable[Stable: planned, not created]
    Canary[Canary: planned, not created]

    Internet <--> NAT
    NAT <--> |Adapter 1: DHCP and outbound| Control
    Control -.-> |Future Adapter 2: static 10.10.10.10/24| Internal
    Internal -.-> |Future static 10.10.10.20/24| Stable
    Internal -.-> |Future static 10.10.10.30/24| Canary
~~~

## Current Network Design

- Adapter 1 uses ordinary NAT with DHCP.
- Outbound connectivity supports package updates and repository access.
- Adapter 2 remains disabled.
- No Internal Network has been created.
- Stable and Canary have not been provisioned.

## Future Network Design

Project 2 will retain Adapter 1 for outbound connectivity and introduce Adapter 2 for isolated server-to-server communication.

The future Internal Network will be named infra-lab.

| Server | Planned private address |
|---|---|
| control | 10.10.10.10/24 |
| stable | 10.10.10.20/24 |
| canary | 10.10.10.30/24 |

The private network will not introduce a default gateway or DNS route.

## Security Considerations

- Ordinary NAT avoids unnecessary direct exposure to the physical LAN.
- The future Internal Network separates private server communication from outbound connectivity.
- Solid diagram connections represent deployed infrastructure.
- Dotted connections represent planned infrastructure that has not been deployed.
