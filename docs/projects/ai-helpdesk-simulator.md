# Helpdesk Simulator

<span class="status status--deployed">Deployed</span>

## How a scenario runs

1. **Proposal.** The administrator picks a scenario, employee and (for real faults) lab workstation, or lets the simulator choose at random. An optional automatic generator can raise incidents on a random timer, with limits on how many can be open.
2. **Preparation.** For a real lab fault, the administrator sets the fault up in the lab and confirms it is ready. Nothing is written until then.
3. **Ticket.** The AI writes the ticket as the employee, describing the symptom in their own words.
4. **Investigation.** The administrator asks questions and works in the lab. The AI replies as the employee, who knows only what they could realistically know.
5. **Verification.** After each attempted fix the administrator records the outcome as passed, failed, inconclusive or not tested.
6. **Resolution.** The administrator resolves and closes the ticket and restores the lab if needed. A debrief shows how the investigation went.

## Scenario types

The catalogue covers typical first and second-line support work, such as access problems to a network drive, locked-out accounts, forced password changes, logon failures caused by system clock differences, an offline printer and onboarding a new starter. Causes and fixes stay hidden until the administrator chooses to reveal them, and revealing is recorded in the debrief.

## Keeping a small model honest

A 4-billion-parameter model will happily invent a convincing answer. Honesty is therefore enforced in the system rather than requested in the prompt.

| Control | Purpose |
|---|---|
| Allow-listed inputs | One module builds every prompt from approved fields only |
| Recorded results only | The AI can report a test result only if the administrator recorded it after the last message |
| Action detection | If the administrator asks the employee to try something, the model is told whether a result exists and must say it will try, not claim an outcome |
| Reply safety net | A reply that claims a result without evidence is replaced automatically |
| Resolution notes hidden | The administrator's fix description is never shown to the AI, so it cannot repeat it back |
| Stale reply check | A reply is dropped if a newer message arrived while it was being generated |
| Human control | The AI cannot change ticket status to resolved or closed |

!!! example "Before and after"

    Early versions answered a request to sign out and back in with "I tried signing out and back in and the problem is still there", although nothing had been tested. After the controls above, the employee says they will try it and reports back only once a result has been recorded.

## Performance

The model runs on CPU inside a virtual machine. A first reply after a period of inactivity takes roughly 20 to 30 seconds while the model loads. Later replies typically take 5 to 15 seconds. Requests are processed one at a time.
