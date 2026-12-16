# Physical Hardware

## Compute hosts

The lab uses two HP ProDesk 400 G3 Small Form Factor computers.

| Component | Specification |
|---|---|
| Model | HP ProDesk 400 G3 SFF |
| Processor | Intel Core i5-6500 |
| Memory | 16 GB DDR4 per host |
| Storage | 256 GB SSD per host (approximately 223.6 GB usable capacity as reported by the operating system) |
| Form factor | Small Form Factor desktop |

Both systems are repurposed hardware. They provide a low-cost platform for learning about server workloads and virtualisation.

## Hardware allocation

The two computers run Proxmox VE independently. Virtual machines are distributed between them to separate some of the simulated business services and client workloads.

| Physical host | Role |
|---|---|
| PVE01 | Core server workloads and one client VM |
| PVE02 | Additional client VM and capacity for future workloads |

## Limitations

The platform has finite CPU, memory and local storage. Workloads therefore need to be planned carefully, especially when several virtual machines are running simultaneously.

The hosts do not provide shared storage, clustered management or automatic high availability. A hardware or host failure can make the virtual machines on that host unavailable until recovery.
