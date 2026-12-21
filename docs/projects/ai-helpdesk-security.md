# Helpdesk Security

<span class="status status--deployed">Deployed</span>

## Design principles

- The AI is a constrained writer, not an operator.
- The helpdesk host is not joined to the domain and holds no directory, administrator or domain controller credentials.
- Sensitive data is excluded when each prompt is built, not filtered afterwards.
- Humans make every consequential decision.

## What the AI cannot do

- Read or change Active Directory, DNS, DHCP, permissions or group memberships.
- Reset passwords or unlock accounts.
- Receive passwords, even ones the administrator used for manual testing.
- Run commands or tools.
- Read private administrator notes.
- Resolve or close tickets.

## Application and host controls

| Area | Controls |
|---|---|
| Authentication | Argon2 password hashing, server-side sessions with sliding expiry, login rate limiting |
| Sessions | Cookie marked `Secure`, `HttpOnly` and `SameSite=Strict` |
| Request protection | Anti-CSRF token required on all state-changing requests |
| Transport | HTTPS only; plain HTTP is refused |
| Browser protection | Content Security Policy, no-sniff, no-framing, no-referrer and no-store headers |
| Service account | Non-root, no login shell, no sudo, sandboxed by systemd, application files read-only to the service |
| Exposure | Database and AI runtime listen on localhost only; the service is not published to the internet |
| Secrets | Held outside source control with restrictive file permissions |
| Backups | Daily compressed database backups with a tested restore |

## Verification

A repeatable test script checks the controls above, including unauthenticated access, cookie flags, CSRF handling, the login rate limit, service-account permissions, the absence of directory credentials and the ports in use. All checks passed at release. Separate testing planted marker text in private notes and confirmed it never reached a prompt.

## Known limitations

- The HTTPS certificate is self-signed, which is acceptable for an isolated lab but not for public use.
- It is a single-administrator system and is not designed for production use.
- The model can occasionally produce awkward wording. Honesty about test results is enforced in code; tone is not guaranteed.
