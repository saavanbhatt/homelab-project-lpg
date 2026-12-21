# Infrastructure Overview

The physical infrastructure consists of two HP ProDesk 400 G3 SFF computers running Proxmox VE 9.3.0. They operate as independent, standalone hosts rather than members of a Proxmox cluster.

Each host provides compute, memory and local SSD storage for virtual machines supporting the simulated London Property Group environment.

## Host allocation

| Host | Virtual machines |
|---|---|
| PVE01 | DC-01, WS-01 |
| PVE02 | FS-01, WS-02, AI-01 |

A Debian virtual machine, `AI-01`, hosts the [AI helpdesk](../projects/ai-helpdesk.md). It runs the application, its database and a local language model, and is isolated from the domain.

## Design considerations

The platform is built from compact, repurposed desktop hardware. This keeps the project affordable while providing hands-on experience with virtualisation, resource allocation, virtual networking and server management.

The hosts are standalone. Their workloads and management are handled separately; this is not a high-availability or clustered design.
