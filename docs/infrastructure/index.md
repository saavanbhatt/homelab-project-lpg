
# Infrastructure Overview

## Introduction

The homelab is built around a virtualised infrastructure designed to simulate the IT environment of a small business.

The environment provides hands-on experience with server administration, virtualisation, networking, identity management and centralised file services.

The infrastructure is built using two physical HP ProDesk systems running Proxmox Virtual Environment (VE).

## Physical Infrastructure

The environment currently consists of two physical virtualisation hosts.

| Component | Specification |
|---|---|
| Manufacturer | HP |
| Model | ProDesk 400 G3 SFF |
| Processor | Intel Core i5-6500 |
| Memory | 16GB DDR4 per host |
| Storage | Approximately 250GB SSD per host |
| Hypervisor | Proxmox VE 9.3.0 |
| Virtualisation | Intel VT-x |

Both hosts operate independently rather than as a Proxmox cluster.

## Virtual Infrastructure

The environment contains the following virtual machines:

| Virtual Machine | Operating System | Primary Role |
|---|---|---|
| DC-01 | Windows Server 2022 | Active Directory, DNS and DHCP |
| FS-01 | Windows Server 2022 | Centralised file services |
| WS-01 | Windows 11 Pro | Employee workstation |
| WS-02 | Windows 11 Pro | Employee workstation |

The virtual machines are distributed across the two physical Proxmox hosts.

## Core Infrastructure Services

### Identity and Access Management

Windows Server 2022 provides Active Directory Domain Services (AD DS), allowing centralised management of user accounts, security groups, computer accounts and authentication.

Group Policy is used to apply centralised security and configuration settings to domain users and workstations.

### Network Services

DNS provides internal name resolution, while DHCP dynamically assigns network configuration to domain-joined workstations.

### File Services

A dedicated Windows Server file server provides departmental and shared network folders.

Access is controlled through Active Directory security groups, share permissions and NTFS permissions.

### Virtualisation

Proxmox VE provides the virtualisation platform used to deploy, manage and operate the Windows Server and Windows client environments.

## Future Development

The infrastructure is being developed further through the following planned projects:

- Local AI server and AI-powered IT helpdesk.
- Simulated employee activity and business workflows.
- Automated IT support processes.
- Security monitoring and SIEM deployment.
- Security incident investigation and response exercises.

## Design Considerations

The environment is intentionally isolated from the home network.

The design prioritises:

- Separation between the homelab and personal devices.
- Centralised identity and access management.
- Controlled access to shared resources.
- Practical experimentation with enterprise technologies.
- Expandability for future infrastructure projects.

---

*This documentation describes the current state of the environment. Planned services are identified separately and will be updated as they are deployed.*
