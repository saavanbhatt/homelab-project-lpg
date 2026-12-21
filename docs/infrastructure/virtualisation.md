# Virtualisation Platform

## Proxmox VE

Both physical hosts run Proxmox Virtual Environment (Proxmox VE) 9.3.0. Proxmox provides the hypervisor platform used to create, configure and manage the lab's virtual machines.

The hosts are configured independently and are not joined into a cluster.

## Virtual machine allocation

| Proxmox host | Virtual machine | Purpose | Status |
|---|---|---|---|
| PVE01 | DC-01 | Windows Server 2022 domain controller, AD DS, DNS and DHCP | <span class="status status--deployed">Deployed</span> |
| PVE01 | WS-01 | Windows 11 Pro client | <span class="status status--deployed">Deployed</span> |
| PVE02 | FS-01 | Windows Server 2022 file services | <span class="status status--deployed">Deployed</span> |
| PVE02 | WS-02 | Windows 11 Pro client | <span class="status status--deployed">Deployed</span> |
| PVE02 | AI-01 | Debian 13 host for the AI helpdesk and local language model | <span class="status status--deployed">Deployed</span> |

## Resource management

Virtual CPU, memory and virtual disk resources are assigned to each VM according to its role and the capacity available on the physical host.

Because the hardware is modest, resource allocation is a practical balancing exercise. The lab avoids treating the platform as if it had enterprise-grade redundancy or capacity.

## Networking

Proxmox virtual networking connects the virtual machines to the dedicated lab network. The network is isolated from the household network. Public documentation does not publish internal IP addresses, domain names or management details.

## Current limitations

- The hosts are standalone, not clustered.
- There is no shared storage or automatic failover.
- Each host has limited local storage and memory.
- The AI model runs on CPU only, so replies take seconds rather than being instant.
