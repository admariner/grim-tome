Live audit · Customer.io US · workspace 100001 · sandbox · 2026-10-24

# Workspace 100001 audit

Facts: 4 automations (1 running) · Nothing was written to the workspace.

## Configuration audit: 2 findings

| Priority | Area | Object | Finding | Risk | Owner | Fix |
|---|---|---|---|---|---|---|
| P1 | Exit conditions | Automation 13 | Exits only on segment 25 | player-protection | Head of CRM | Add the RG exits |
| 2 | Frequency | Default cap | No daily rule | compliance | CRM Manager | |

## Findings

### P1 · Running automation 13 exits only on segment 25
- Risk: urgent
- Owner: CRM Manager
- Area: Exit conditions
- Docs: [Exit conditions](https://docs.customer.io/journeys/send/campaigns/exit-conditions/)
- Objects: [Automation 13](https://eu.fly.customer.io/workspaces/100001/journeys/automations/13/overview), [Broadcast 8](https://fly.customer.io/workspaces/100001/journeys/broadcasts/newsletter/8)
- Finding: Exits only on segment 25.
- Fix: Add the RG exits.
- Agent task: Update the exit conditions of automation 13 now.
- Verify:

Legal/compliance review required: have qualified legal and compliance counsel review this design in every target jurisdiction before deployment.
