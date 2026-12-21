# Group Policy

## Overview

Group Policy is used to centrally manage selected settings for domain users and computers in the simulated environment.

Policies are linked to appropriate organisational units so that settings can be applied to the intended users or devices.

## Current use

Group Policy is used for selected management settings, including drive mapping for access to shared file resources. Security groups and policy targeting help control which users receive particular mappings.

Drive letters are assigned per department, with an additional common drive for company-wide files. Other policies cover domain password and lockout rules, server audit logging and workstation firewall settings.

These policies are also the source of realistic faults for the helpdesk simulator, for example drives that fail to map or accounts that lock out.

## Testing and troubleshooting

Policy behaviour is checked on client systems to confirm that the expected policy is applied. Useful Windows tools include:

| Command | Purpose |
|---|---|
| `gpupdate /force` | Requests an update of Group Policy settings |
| `gpresult /r` | Displays a summary of applied Group Policy |
| `gpresult /h report.html` | Generates a detailed Group Policy report |

When a setting does not apply as expected, relevant checks include OU placement, security filtering, group membership, policy link status and whether the client has refreshed its policy.

## Security considerations

Policies should be scoped deliberately and tested before being applied broadly. Public documentation avoids publishing internal policy configurations or sensitive environment details.
