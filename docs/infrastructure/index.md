# Infrastructure Overview

The physical infrastructure consists of two HP ProDesk 400 G3 SFF computers running Proxmox VE 9.3.0. They operate as independent, standalone hosts rather than members of a Proxmox cluster.

Each host provides compute, memory and local SSD storage for virtual machines supporting the simulated London Property Group environment.

## Host allocation

| Host | Virtual machines |
|---|---|
| PVE01 | DC-01, FS-01, WS-01 |
| PVE02 | WS-02 |

```mermaid
flowchart LR
    subgraph PVE01
        DC01[DC-01]
        FS01[FS-01]
        WS01[WS-01]
    end
    subgraph PVE02
        WS02[WS-02]
    end
```

An additional Debian virtual machine for the planned AI helpdesk is intended for future deployment. It is not currently part of the running environment.

## Design considerations

The platform is built from compact, repurposed desktop hardware. This keeps the project affordable while providing hands-on experience with virtualisation, resource allocation, virtual networking and server management.

The hosts are standalone. Their workloads and management are handled separately; this is not a high-availability or clustered design.
