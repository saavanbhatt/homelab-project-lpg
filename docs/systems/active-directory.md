# Active Directory

## Overview

Active Directory Domain Services (AD DS) provides centralised identity and directory management for the simulated organisation.

A Windows Server 2022 virtual machine is deployed as the domain controller. It hosts AD DS and DNS for the isolated lab environment.

## Directory structure

The directory is organised to represent the fictional organisation. Organisational units (OUs) are used to structure directory objects and support the application of appropriate Group Policy settings.

The environment contains fictional employee accounts and security groups. A separate privileged account is used for administrative tasks rather than relying on a standard user account for elevated activity.

Employees sit in department organisational units (Management, HR, Finance, Sales, Property Management and IT) beneath a single top-level LPG container, alongside separate containers for computers, groups, service accounts and administration. New starters are created in their department and added to the matching group, so no new structure is needed.

## Identity and access

Active Directory is used to manage:

- User accounts.
- Organisational units.
- Security groups.
- Domain-joined computer accounts.
- Authentication for supported domain resources.

Security groups help manage access consistently, rather than assigning permissions individually wherever group-based access is suitable. Access follows the AGDLP pattern: accounts go into global groups per department, which are nested into domain local groups that carry the resource permissions.

The domain password and account lockout policy is configured centrally and is used to create realistic support scenarios, such as locked-out accounts, in the [helpdesk](../projects/ai-helpdesk.md).

## DNS integration

DNS supports locating domain services and resolving names within the lab. Active Directory relies on correctly configured DNS to support domain operations.

## Security considerations

The environment is isolated and uses fictional identities. Public documentation does not disclose the internal domain name, account names, passwords, IP addresses or detailed privileged administration procedures.
