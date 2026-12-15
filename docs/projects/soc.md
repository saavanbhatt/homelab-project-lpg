# Security Operations Centre (SOC) Lab

## Project Overview

The planned Security Operations Centre (SOC) project will extend the homelab into security monitoring, threat detection and incident response.

The objective is to develop practical experience with the technologies and workflows used by security operations teams.

## Project Objectives

The project aims to:

- Monitor endpoint activity.
- Collect and analyse security events.
- Detect suspicious behaviour.
- Investigate security alerts.
- Develop incident response procedures.
- Simulate defensive security operations.

## Planned Technology

| Technology | Intended Purpose |
|---|---|
| Wazuh | Security monitoring and SIEM |
| Linux | SIEM server platform |
| Windows 11 | Monitored endpoints |
| Kali Linux | Controlled security testing |
| Proxmox VE | Virtualisation and lab infrastructure |

## Planned Architecture

A dedicated physical or virtual server will host the security monitoring platform.

Windows endpoints will act as monitored systems, forwarding relevant security events to the monitoring platform.

A separate testing environment will be used to generate controlled security events for investigation.

## Blue Team Activities

The defensive side of the lab will focus on:

- Monitoring security alerts.
- Reviewing endpoint events.
- Investigating suspicious activity.
- Identifying potential threats.
- Documenting findings.
- Developing incident response procedures.

## Red Team Activities

Controlled security testing will be used to generate events for the defensive environment.

Testing will take place only within authorised, isolated lab systems.

## Security Considerations

The project will use isolated environments and controlled testing activities.

No testing will be conducted against systems without explicit authorisation.

## Current Status

This project is planned for future development. The SOC infrastructure and monitoring platform are not yet operational.

## Future Development

Planned work includes deploying Wazuh, enrolling endpoints, configuring detection rules and developing practical red-team and blue-team exercises.
