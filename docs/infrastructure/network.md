# Network Architecture

## Overview

The homelab operates on a dedicated, isolated network, separate from the household network.

This provides a controlled environment for experimenting with network services, domain infrastructure and security configurations without affecting personal devices.

## Network Design

The network uses a dedicated physical switch to connect the Proxmox hosts and management workstation.

Virtual machines connect to the physical network through Proxmox virtual network bridges.

The network is designed to support:

- Communication between domain-joined systems.
- Internal DNS name resolution.
- DHCP address allocation.
- Centralised server and workstation management.
- Future AI and cybersecurity services.

## Network Components

| Component | Role |
|---|---|
| Physical network switch | Connects physical homelab devices |
| Proxmox virtual bridges | Connect virtual machines to the network |
| DC-01 | Provides DNS and DHCP services |
| Management workstation | Used to administer the infrastructure |
| Virtual machines | Provide business services and employee workstations |

## IP Addressing

The environment uses a private IPv4 addressing scheme.

Static addressing is used for infrastructure devices and servers, while DHCP is used to assign addresses to client workstations.

Specific IP addresses and internal network details are intentionally excluded from this public documentation.

## Network Services

### DNS

The domain controller provides internal DNS services.

DNS allows domain-joined computers and servers to locate infrastructure services and communicate using hostnames.

### DHCP

The domain controller also provides DHCP services.

DHCP automatically assigns network configuration to client workstations, reducing the need to configure each device manually.

### Virtual Networking

Proxmox uses virtual network bridges to connect virtual machines to the physical network.

This allows virtual machines running on different physical hosts to communicate within the homelab environment.

## Network Isolation

The homelab is intentionally separated from the household network.

This design provides a dedicated environment for testing configurations, troubleshooting network services and developing infrastructure projects.

The environment does not currently rely on internet connectivity.

## Future Development

Potential improvements include:

- VLAN-based network segmentation.
- Dedicated firewall and routing services.
- Network traffic monitoring.
- Additional isolated testing networks.
- Network security monitoring and analysis.
