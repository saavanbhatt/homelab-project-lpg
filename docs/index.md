# London Property Group

## Simulated Business IT Infrastructure Homelab

An independent homelab project focused on designing, building and managing a simulated small-business IT environment.

**London Property Group (LPG) is a fictional organisation created solely for this project.** The environment is built and operated independently at home for practical learning and skills development. It is not work commissioned by, or infrastructure belonging to, a real company.

The project recreates selected elements of a small organisation's IT environment, including virtualisation, Windows Server, identity and access management, networking and centralised file services.

## Project at a glance

- **Project type:** Independent homelab / simulated business
- **Organisation:** London Property Group (fictional)
- **Virtualisation:** Proxmox VE 9.3.0
- **Server platform:** Windows Server 2022
- **Client platform:** Windows 11 Pro
- **Physical infrastructure:** Two HP ProDesk 400 G3 SFF hosts
- **Current focus:** Core infrastructure and systems administration

## Infrastructure overview

The lab uses two standalone Proxmox VE hosts to run virtual machines for the simulated organisation. The environment includes a Windows Server domain controller, a separate file server and Windows 11 client systems.

The network is isolated from the household network. Public documentation intentionally omits internal addressing, domain details, credentials and other sensitive configuration information.

## Development roadmap

### Implemented
- Two Proxmox VE hosts installed and configured.
- Windows Server 2022 virtual machines deployed.
- Active Directory Domain Services and DNS configured.
- DHCP service configured.
- Windows 11 client systems joined to the domain.
- Centralised file services using SMB and NTFS/share permissions.
- Group Policy used for selected management settings and drive mappings.

### Planned
- AI-assisted helpdesk prototype using a controlled, permission-limited integration.
- Security monitoring and incident investigation capabilities.
- Further documentation, testing and hardening.

Project status is described on each relevant page. Planned features should not be interpreted as already deployed.

## Explore the project

Use the navigation to explore the project scope, hardware, virtualisation platform, network design, Windows services and planned development work.

---

**Disclaimer:** London Property Group is fictional. This is a personal educational homelab project and does not represent a real business, client engagement or production deployment.
