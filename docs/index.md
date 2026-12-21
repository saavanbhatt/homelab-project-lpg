<div class="lpg-hero" markdown>

# London Property Group

## Simulated Business IT Infrastructure Homelab

An independent homelab project focused on designing, building and managing a simulated small-business IT environment.

</div>

**London Property Group (LPG) is a fictional organisation created solely for this project.** The environment is built and operated independently at home for practical learning and skills development. It is not work commissioned by, or infrastructure belonging to, a real company.

The project recreates selected elements of a small organisation's IT environment, including virtualisation, Windows Server, identity and access management, networking and centralised file services. A custom AI-assisted helpdesk lets fictional employees raise tickets for faults that are fixed for real in the lab.

## Project at a glance

<div class="grid cards glance" markdown>

- :material-flask-outline:{ .lg .middle } **Project type**

    ---

    Independent homelab / simulated business

- :material-office-building-outline:{ .lg .middle } **Organisation**

    ---

    London Property Group (fictional)

- :material-server:{ .lg .middle } **Virtualisation**

    ---

    Proxmox VE 9.3.0

- :fontawesome-brands-windows:{ .lg .middle } **Server platform**

    ---

    Windows Server 2022

- :material-laptop:{ .lg .middle } **Client platform**

    ---

    Windows 11 Pro

- :material-desktop-tower:{ .lg .middle } **Physical infrastructure**

    ---

    Two HP ProDesk 400 G3 SFF hosts

- :material-target:{ .lg .middle } **Current focus**

    ---

    Systems administration and AI helpdesk development

</div>

## Infrastructure overview

The lab uses two standalone Proxmox VE hosts to run virtual machines for the simulated organisation. The environment includes a Windows Server domain controller, a separate file server, Windows 11 client systems and a Linux host running the AI helpdesk.

The network is isolated from the household network. Public documentation intentionally omits internal addressing, domain details, credentials and other sensitive configuration information.

## Development roadmap

<div class="grid" markdown>

!!! success "Implemented"

    - Two Proxmox VE hosts installed and configured.
    - Windows Server 2022 virtual machines deployed.
    - Active Directory Domain Services and DNS configured.
    - DHCP service configured.
    - Windows 11 client systems joined to the domain.
    - Centralised file services using SMB and NTFS/share permissions.
    - Group Policy used for selected management settings and drive mappings.
    - Custom IT helpdesk with a local AI employee simulator, deployed over HTTPS with backups and security testing.

!!! info "Planned"

    - Security monitoring and incident investigation capabilities.
    - Further helpdesk scenarios and reporting.
    - Further documentation, testing and hardening.

</div>

Project status is described on each relevant page. Planned features should not be interpreted as already deployed.

## Explore the project

Use the navigation to explore the project scope, hardware, virtualisation platform, network design, Windows services, the AI helpdesk and planned development work.

<div class="grid cards tiles" markdown>

- :material-clipboard-text-outline:{ .lg .middle } [Project](project/index.md)
- :material-server-network:{ .lg .middle } [Infrastructure](infrastructure/index.md)
- :fontawesome-brands-windows:{ .lg .middle } [Systems](systems/index.md)
- :material-code-braces:{ .lg .middle } [Development](projects/ai-helpdesk.md)
- :material-star-outline:{ .lg .middle } [Technical Skills](skills.md)

</div>

!!! warning "Disclaimer"

    London Property Group is fictional. This is a personal educational homelab project and does not represent a real business, client engagement or production deployment.
