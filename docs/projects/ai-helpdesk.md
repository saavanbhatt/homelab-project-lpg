# AI-Powered IT Helpdesk

## Project Overview

The AI-powered IT helpdesk is a planned project designed to simulate an internal IT support function within the homelab's fictional business environment.

The objective is to develop a locally hosted AI system capable of interacting with simulated employees, understanding support requests and assisting with IT service management workflows.

## Project Objectives

The project aims to:

- Simulate realistic employee IT support requests.
- Generate and manage helpdesk tickets.
- Provide AI-assisted troubleshooting.
- Simulate employee interactions and business workflows.
- Integrate with the existing Windows infrastructure.
- Explore locally hosted AI models and automation.

## Planned Technology Stack

| Technology | Intended Purpose |
|---|---|
| Ollama | Local AI model hosting |
| Python | Application logic and automation |
| FastAPI | Backend API |
| PostgreSQL | Application and ticket database |
| Active Directory | Read-only identity integration |
| Proxmox VE | Virtualisation platform |

## Planned Architecture

The AI platform is intended to run within a dedicated Linux virtual machine.

The application will communicate with locally hosted AI models and a database to process support requests and maintain ticket information.

Integration with the simulated business environment will allow the system to use relevant employee and infrastructure context.

## Automation

Future development may include controlled automation for selected support workflows.

Any actions affecting user accounts, permissions or infrastructure will require appropriate safeguards and authorisation.

The AI system will not receive unrestricted administrative credentials.

## Security Considerations

Security is a key design consideration.

The project will prioritise:

- Restricted service permissions.
- Controlled access to infrastructure.
- Protection of employee information.
- Auditability of automated actions.
- Human approval for sensitive administrative operations.
- Local processing where practical.

## Current Status

This project is in the planning and design stage. The AI platform and helpdesk application have not yet been deployed.

## Future Development

Development will progress through infrastructure deployment, local model configuration, backend development, database integration and controlled automation.
