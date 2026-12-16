# AI Helpdesk

<span class="status status--planned">Planned</span>

## Project concept

The planned AI helpdesk is an extension of the London Property Group homelab. It is intended to simulate an internal IT support assistant for the fictional organisation.

The aim is to explore how a locally hosted language model and a small application backend could assist with support requests and selected routine tasks.

## Proposed technology

The current design direction includes:

- **Ollama:** local model runtime.
- **Python:** application logic and integrations.
- **FastAPI:** application API.
- **PostgreSQL:** ticket and application data storage.
- **LDAP integration:** limited directory lookups where required.
- **Controlled Windows automation:** narrowly scoped, explicitly approved actions.

These are proposed components. The helpdesk has not yet been deployed as an operational service in this environment.

## Safety and permissions

The AI component should not receive unrestricted domain administrator credentials or general-purpose control over Active Directory.

Any future integration should use least-privilege access, narrowly defined actions, validation, logging and human approval for sensitive changes. Credentials should be stored securely and never embedded in prompts or public documentation.

## Development goals

1. Deploy and configure the application host.
2. Build a basic ticket submission and tracking workflow.
3. Add a locally hosted model.
4. Implement controlled, read-only directory lookups.
5. Evaluate narrowly scoped automation with safeguards.
6. Test, document and review the security model.

The project status will be updated as components are actually implemented and tested.
