
# Proxmox Virtualisation Infrastructure

## Overview

The homelab uses Proxmox Virtual Environment (VE) as its primary virtualisation platform.

Proxmox VE is an open-source, Type 1 hypervisor based on Debian Linux. It provides a web-based management interface for deploying, configuring and managing virtual machines and containers.

The environment operates across two independent physical hosts.

## Hypervisor Configuration

Both physical hosts run Proxmox VE 9.3.0.

| Specification | PVE01 | PVE02 |
|---|---|---|
| Manufacturer | HP | HP |
| Model | ProDesk 400 G3 SFF | ProDesk 400 G3 SFF |
| CPU | Intel Core i5-6500 | Intel Core i5-6500 |
| CPU Cores | 4 | 4 |
| RAM | 16GB | 16GB |
| Storage | Approximately 250GB | Approximately 250GB |
| Hypervisor | Proxmox VE 9.3.0 | Proxmox VE 9.3.0 |

## Virtual Machine Deployment

Virtual machines are distributed between the two hosts according to their intended roles and available hardware resources.

### PVE01

| Virtual Machine | Operating System | Purpose |
|---|---|---|
| DC-01 | Windows Server 2022 | Active Directory, DNS and DHCP |
| FS-01 | Windows Server 2022 | File and shared storage services |
| WS-01 | Windows 11 Pro | Employee workstation |

### PVE02

| Virtual Machine | Operating System | Purpose |
|---|---|---|
| WS-02 | Windows 11 Pro | Employee workstation |
| AI-01 | Debian Linux | Planned local AI and helpdesk platform |

AI-01 is planned for future deployment and is not yet operational.

## Storage Architecture

Each Proxmox host has its own local storage.

The installation uses:

- Local storage for ISO images and other host-level resources.
- Local LVM-thin storage for virtual machine disks.

The hosts do not currently share storage.

## Networking

Both Proxmox hosts connect to the isolated homelab network through their virtual network bridges.

The primary bridge, `vmbr0`, provides connectivity between virtual machines and the physical network.

The virtual machines use VirtIO network adapters.

## Management

Proxmox provides a browser-based management interface accessible from the dedicated Linux management workstation.

SSH is also enabled for command-line administration.

The two Proxmox hosts are managed independently and are not configured as a cluster.

## Resource Management

The physical hosts have limited hardware resources, so virtual machine CPU, memory and storage allocations are managed carefully.

Resource allocation considers:

- Available physical memory.
- CPU capacity.
- Virtual disk capacity.
- The workloads running on each host.
- Future infrastructure expansion.

## Future Development

Planned improvements include:

- Dedicated backup storage.
- Scheduled virtual machine backups.
- Backup restoration testing.
- Further resource optimisation.
- Deployment of additional infrastructure services.
