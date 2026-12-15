# Active Directory

## Overview

Active Directory Domain Services (AD DS) provides centralised identity and access management within the simulated business environment.

It allows users, computers and other network resources to be managed centrally rather than requiring individual local accounts on every workstation.

## Domain Infrastructure

Windows Server 2022 is used to host the Active Directory domain controller.

The domain controller provides:

- User authentication.
- Computer account management.
- Organisational Unit management.
- Security group management.
- DNS integration.
- Group Policy distribution.

Specific domain names and internal addressing information are excluded from this public documentation.

## Organisational Unit Structure

Organisational Units (OUs) are used to organise users and computers according to their business roles.

The structure separates departments and administrative objects, making it easier to apply policies and manage permissions.

The OU design supports:

- Departmental organisation.
- Separation of user and computer accounts.
- Targeted Group Policy application.
- Easier administration and delegation.

## User and Group Management

User accounts represent individual employees within the simulated organisation.

Security groups are used to assign permissions based on departmental responsibilities.

This approach simplifies access management because permissions can be assigned to groups rather than individual users.

A separate privileged administrative account is used for administrative tasks.

## Authentication and Access Control

Active Directory provides centralised authentication for domain-joined Windows workstations.

Users authenticate using their domain accounts, allowing access to authorised network resources.

## Security Considerations

The design follows several security principles:

- Standard accounts are used for everyday activities.
- Privileged accounts are separated from standard accounts.
- Access is assigned according to job responsibilities.
- Security groups are used to manage permissions.
- Group Policy is used to enforce configuration requirements.

## Future Development

Planned improvements include additional account security controls, auditing and further administrative automation.
