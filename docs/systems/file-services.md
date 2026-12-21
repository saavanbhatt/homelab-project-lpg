# File Services

## Overview

A dedicated Windows Server 2022 virtual machine provides centralised file services for the simulated organisation.

Shared folders are made available to domain users over Server Message Block (SMB). Access is controlled using a combination of share permissions and NTFS permissions.

## Access management

Security groups are used to represent access requirements for different areas of the fictional organisation. Permissions are assigned to groups where practical, making access easier to manage as users or responsibilities change.

Group Policy is used to map relevant shared locations for users. The intended mappings depend on the user's group membership and policy targeting.

The file server provides one share per department plus a company-wide public share. Each department share is reachable only by that department's domain local group, following the AGDLP model described under [Active Directory](active-directory.md).

## Permission model

Both share-level and NTFS permissions contribute to the effective access a user receives. The configuration should be reviewed as a whole rather than treating either permission layer in isolation.

## Testing

Access should be tested using representative standard user accounts, confirming that users can reach resources they are authorised to use and cannot access restricted areas.

## Security

The file server is part of the isolated homelab. Public documentation does not include share paths, internal server addresses, account credentials or detailed access-control listings.
