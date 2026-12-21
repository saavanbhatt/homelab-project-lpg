# AI Helpdesk

<span class="status status--deployed">Deployed</span>

## Overview

The LPG IT Helpdesk is a custom-built ticketing system with an **AI employee simulator**. The fictional employees of London Property Group are played by a locally hosted language model. They raise tickets, answer questions and react to troubleshooting, while the administrator investigates and fixes real faults in the homelab.

It exists to practise a realistic service-desk workflow (triage, investigation, communication, resolution and documentation) against a live Active Directory environment, without needing real users.

!!! info "The AI never touches the lab"

    The model only writes text. It has no access to Active Directory, the servers, passwords or administrator tools, and it cannot resolve or close tickets. Every fix is done by hand and every test result is recorded by a human.

## Architecture

```mermaid
flowchart LR
    ADMIN["Administrator<br/>(browser, HTTPS)"] --> APP
    subgraph AI01["AI-01 (Debian 13)"]
        APP["FastAPI + React app"]
        DB[("PostgreSQL")]
        WORKER["Simulator worker"]
        LLM["Ollama<br/>Qwen3 4B<br/>(local only)"]
        APP <--> DB
        WORKER <--> DB
        WORKER -->|"allow-listed fields only"| LLM
    end
    ADMIN -. "investigates and fixes by hand" .-> LAB["Lab servers<br/>and workstations"]
```

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, psycopg, Argon2 |
| Database | PostgreSQL 17 |
| Frontend | React with Vite, served by the backend |
| AI | Ollama running a Qwen3 4B model on CPU, with no internet dependency |
| Host | One Debian 13 virtual machine (4 vCPU, 8 GB RAM) on `PVE02` |

## What it does

<div class="grid cards" markdown>

- :material-ticket-outline:{ .lg .middle } **Ticketing**

    ---

    Incidents and service requests with numbered tickets, priorities, categories, SLA timers, internal notes, linked tickets, auto-close and a full activity timeline.

- :material-robot-outline:{ .lg .middle } **AI employees**

    ---

    The model writes tickets and replies as fictional staff members, using only what that employee would know.

- :material-flask-outline:{ .lg .middle } **Real lab faults**

    ---

    Scenarios can be set up as genuine faults in the lab. The administrator diagnoses and repairs them, then records the result.

- :material-chart-box-outline:{ .lg .middle } **Training and debrief**

    ---

    Hidden causes, recorded verifications and a debrief showing difficulty, time to resolve and SLA outcome.

- :material-view-dashboard-outline:{ .lg .middle } **Dashboard**

    ---

    Ticket volumes, priorities, departments and activity in light and dark themes.

- :material-cog-outline:{ .lg .middle } **Administration**

    ---

    Editable SLA and auto-close settings, an AI status check and nightly database backups.

</div>

## Workflow

```mermaid
flowchart TD
    A["Scenario proposed<br/>(manual, random or automatic)"] --> B{"Reality label"}
    B -->|"Real lab fault"| C["Administrator sets up the fault<br/>and approves it"]
    B -->|"Simulated incident or lab task"| D
    C --> D["AI writes the ticket as the employee"]
    D --> E["Administrator investigates and replies"]
    E --> F["AI replies using only the employee's knowledge<br/>and recorded results"]
    F --> E
    E --> G["Administrator fixes the issue and records a verification"]
    G --> H["Resolve, close, restore the lab, debrief"]
```

Every scenario carries one of three labels so it is always clear what is real:

| Label | Meaning |
|---|---|
| **Real lab fault** | A genuine fault set up in the lab and fixed by the administrator |
| **Simulated incident** | The problem exists only in the story |
| **Lab task** | A real change to carry out, such as onboarding a new starter |

Read more about [how the simulator works](ai-helpdesk-simulator.md) and the [security design](ai-helpdesk-security.md).

## What I learned

- Small models invent details. Telling a 4B model "never make up test results" was not enough, because it claimed it had tried fixes it had not. The reliable fix was structural: the model can only repeat results the administrator has recorded, and a code-level check replaces any reply that claims otherwise.
- Security belongs in the data layer. Sensitive fields are excluded in the database query that builds each prompt, so they cannot leak by accident.
- Offline environments need disciplined deployment. Software moves in on verified ISO images with checksums, and every change is backed up and tested before the service restarts.

## Project status

The first release is deployed, secured and tested. A read-only component that would verify fixes automatically was considered and deliberately left out, so the AI has no path into the lab systems.
