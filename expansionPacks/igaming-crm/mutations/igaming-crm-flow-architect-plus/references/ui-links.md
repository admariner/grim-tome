# Customer.io UI deep links

Context: every link to a Customer.io page in any deliverable (ledger, page,
spreadsheet, data file, copied prompt). Moved from SKILL.md in 1.3.1.

These are the only link patterns; `protocols/live-audit.md`, the page
template and the fixtures follow them, and the validator checks them (C31).
HOST is always
`https://fly.customer.io`, in every region (EU workspaces too; never
`eu.fly.customer.io`, and never the API base URL). WS is the workspace ID.
Object pages end in `/overview`, never at the bare ID.

| Object | URL |
|---|---|
| Automation | HOST/workspaces/WS/journeys/automations/ID/overview |
| Broadcast | HOST/workspaces/WS/journeys/broadcasts/newsletter/ID/overview |
| Segment | HOST/workspaces/WS/journeys/segments/ID/overview |
| Segment people | HOST/workspaces/WS/journeys/segments/ID/people |
| Frequency caps | HOST/workspaces/WS/settings/actions/message_frequency_limits |

Build every link, and every link inside a copied prompt, from one set of
builders, and before delivery check that no link ends at a bare numeric ID
and none starts with another host. Spreadsheets and data files use the same
patterns.

