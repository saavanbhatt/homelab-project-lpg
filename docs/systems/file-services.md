# File Services and Access Control

## Overview

The homelab uses a dedicated Windows Server 2022 file server to provide centralised storage for the simulated business.

The file server allows employees to access shared resources according to their departmental responsibilities.

## File Server Infrastructure

A separate member server hosts the file-sharing services.

SMB (Server Message Block) is used to provide network access to shared folders from domain-joined Windows workstations.

## Departmental Storage

The file structure is designed around the organisation's departments and shared business resources.

Examples include:

- Management
- Human Resources
- Finance
- Sales
- Property Management
- IT
- Public resources

This structure provides a logical organisation for business documents and shared files.

## Access Control

Access is managed through a combination of Active Directory security groups, SMB share permissions and NTFS permissions.

Security groups are used to control which employees can access particular resources.

This reduces the need to assign permissions individually to every employee.

## Permission Design

The file server follows the principle of least privilege.

Users should only receive the access required to perform their responsibilities.

The design considers:

- Share permissions.
- NTFS permissions.
- Security group membership.
- Inheritance.
- Read and modify access.
- Separation of departmental resources.

## Network Drive Mapping

Group Policy Preferences are used to map network drives automatically.

Drive mappings are targeted according to employee group membership, ensuring users receive the appropriate departmental resources.

## Security Considerations

File access is restricted through centrally managed permissions.

The separation of departmental resources helps reduce unauthorised access to business information.

## Future Development

Planned improvements include:

- Backup and recovery procedures.
- File access auditing.
- Improved data protection.
- Testing file restoration.
- Further permission reviews.
