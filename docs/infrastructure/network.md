# Network Architecture

## Overview

The lab uses a dedicated, isolated network for the simulated business environment. It is separate from the household network and is intended to keep experimentation contained within the homelab.

The network connects the Proxmox hosts and the virtual machines running the simulated servers and client workstations.

```mermaid
flowchart LR
    subgraph RACK["Server rack"]
        direction LR
        subgraph PVE01
            direction TB
            DC01["DC-01"]
            WS01["WS-01"]
        end
        subgraph PVE02
            direction TB
            FS01["FS-01"]
            WS02["WS-02"]
            AI01["AI-01"]
        end
        SW{{"Switch"}}
    end
    LAPTOP["Management laptop<br/>(outside server rack)"]

    PVE01 --- SW
    PVE02 --- SW
    SW --- LAPTOP
```

## Core network services

The Windows Server environment provides selected network services:

- **DNS:** supports name resolution within the lab domain.
- **DHCP:** provides network configuration to clients.
- **Active Directory:** provides centralised identity and domain services.
- **Helpdesk:** the AI helpdesk host serves its web interface over HTTPS to the management laptop only.

Proxmox virtual networking provides connectivity between the virtual machines and the physical lab network.

## Isolation and security

The lab is not intended to expose its management interfaces or internal services to the public internet. Internal addressing, domain information, device-level configuration and administrative details are deliberately omitted from this public documentation.

## Future improvements

Potential future work includes documenting a more detailed logical network diagram, introducing segmented lab networks and evaluating dedicated firewall functionality. These are future considerations, not claims about the current deployment.
