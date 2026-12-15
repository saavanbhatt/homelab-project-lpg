# Group Policy Management

## Overview

Group Policy provides centralised configuration and security management for domain-joined Windows users and computers.

It allows administrators to apply consistent settings without manually configuring every workstation.

## Implementation

Group Policy Objects (GPOs) are managed through the Group Policy Management Console (GPMC).

Policies are linked to appropriate Organisational Units so that settings can be targeted at specific users or computers.

## Policy Management

The homelab uses Group Policy to support centralised workstation and user configuration.

Examples of policy areas include:

- User environment configuration.
- Security settings.
- Desktop and system restrictions.
- Network drive mappings.
- Administrative configuration.

## Drive Mapping

Network drives are mapped centrally using Group Policy Preferences.

Drive mappings are targeted using security group membership and item-level targeting.

This allows employees to receive access to the network locations relevant to their department and responsibilities.

## Troubleshooting

Group Policy troubleshooting involves checking whether policies have been applied correctly.

Useful Windows administration tools include:

| Command | Purpose |
|---|---|
| gpupdate /force | Refreshes Group Policy |
| gpresult /r | Displays applied Group Policy information |
| gpresult /h report.html | Generates a detailed HTML report |
| rsop.msc | Displays the Resultant Set of Policy |

## Security Considerations

Policies are designed to provide consistent configurations while avoiding unnecessary restrictions on users.

Administrative permissions are kept separate from standard employee access.

## Future Development

Further work will focus on improving workstation security, refining policy targeting and expanding centralised configuration management.
