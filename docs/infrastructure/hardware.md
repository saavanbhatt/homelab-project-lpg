# Hardware Infrastructure

## Overview

The homelab is built using two HP ProDesk 400 G3 Small Form Factor (SFF) desktop computers.

These systems provide the physical computing resources required to run the virtualisation environment and host the simulated business infrastructure.

## Physical Hosts

| Specification | PVE01 | PVE02 |
|---|---|---|
| Manufacturer | HP | HP |
| Model | ProDesk 400 G3 SFF | ProDesk 400 G3 SFF |
| Processor | Intel Core i5-6500 | Intel Core i5-6500 |
| CPU Cores | 4 | 4 |
| Memory | 16GB DDR4 | 16GB DDR4 |
| Storage | 256GB SSD | 256GB SSD |
| Hypervisor | Proxmox VE | Proxmox VE |

## Hardware Roles

Both systems operate as independent virtualisation hosts.

**PVE01** hosts the primary business infrastructure, including the domain controller, file server and an employee workstation.

**PVE02** hosts an additional employee workstation and provides capacity for future infrastructure projects.

## Hardware Selection

The HP ProDesk systems were selected because they offer:

- Relatively compact physical dimensions.
- Intel processor-based virtualisation support.
- Upgradeable memory and storage.
- Low power consumption compared with larger server hardware.
- Sufficient resources for a small virtualised learning environment.

Using existing desktop hardware also keeps the cost of developing the homelab relatively low.

## Resource Limitations

The systems have limited memory and storage compared with enterprise server hardware.

As a result, virtual machine resources must be allocated carefully to avoid exhausting available capacity.

Storage management and backup planning are important considerations as the environment expands.

## Future Hardware Development

Potential improvements include:

- Additional storage capacity.
- Dedicated backup storage.
- Increased memory.
- Additional virtualisation hardware.
- Improved physical network infrastructure.

---

*The hardware configuration is subject to change as the homelab develops.*
