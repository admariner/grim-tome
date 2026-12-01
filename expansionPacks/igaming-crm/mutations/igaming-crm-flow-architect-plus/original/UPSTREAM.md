<!-- Provenance: unmodified SKILL.md of the claude.ai account skill igaming-crm-flow-architect-plus v1.2.0 (MIT, admariner), the source of truth for this pack. The full original (protocols, references, templates, scripts) is that account skill; only this router is kept here. -->

---
name: "igaming-crm-flow-architect-plus"
description: "Builds, smoke-tests and audits iGaming (casino, sportsbook) CRM in a Customer.io workspace through the official Customer.io MCP, and drives Customer.io's MCP skills and commands and the customerio-pack under iGaming rules. Turns a CRM design (suppression gate, segments, topics, frequency caps, webhooks, journeys) into workspace objects in a safe, idempotent order, leaves automations in draft with responsible-gambling exits, writes a build sheet and rollback list, proves the gate with parked synthetic profiles, and audits a live workspace read-only. Can produce the design first. Use when the user asks to build, deploy or create a CRM blueprint, segment set, suppression gate or journey in Customer.io, to smoke-test a build or live gate, to audit, health-check or report on a gambling operator's Customer.io workspace, or to brief its backend team. Not for pure design with no workspace (igaming-crm-flow-architect), or generic Customer.io troubleshooting or SDK setup (customerio-pack)."
license: MIT
compatibility: Requires the official Customer.io MCP server (cio_* tools) for BUILD and LIVE-AUDIT; design modes work without it.
metadata:
  version: "1.6.0"
---

# iGaming CRM Flow Architect Plus

Designs player-lifecycle CRM for casino and sportsbook operators and builds it in
Customer.io. The design layer (blueprints, flows, segment and gate libraries)
feeds a fixed, dependency-ordered build through the official Customer.io MCP.
Customer.io's own skills own the platform mechanics; this skill owns the
iGaming policy and the order. Tools are named bare (`cio_read_api`) because the server prefix differs by
region and install (for example `mcp-eu_customer_io:cio_read_api`).

## Hard rules (every mode, in this order)
1. Never activate, start, restart or schedule an automation; never send anything
   (no test sends, no events, no broadcast triggers, no `sending_state:
   "automatic"`); never delete people or objects (`cio_delete_api` is never
   called); never call `suppress`, which deletes the profile and its audit
   trail. Activation and every deletion belong to the user. The one exception
   to "no writes to people" is rule 9.
2. Choose the workspace explicitly every run: list the allowed workspaces from
   `cio_auth_status`, ask which one, never assume or reuse an earlier answer.
   Detail: `references/workspace-safety.md`.
3. Preview every write with `dry_run` and show the previews to the user, grouped
   per build stage, before executing that stage. No approval, no write.
4. Read the Customer.io skill (`cio_skills_read`) for each resource type before
   touching it; the API has silent failures a schema does not show. Map:
   `references/build-order.md`.
5. Find by name before create. Object names carry the spec ID
   (`references/object-naming.md`), so a re-run finds and reuses what exists
   instead of duplicating it.
6. Every marketing automation (MKT_, VIP_) gets the RG exit conditions
   (`templates/rg-exit-block.md`), a subscription topic and a frequency-cap
   opt-in, or it is not created.
7. End every BUILD with the build sheet, the rollback list
   (`templates/build-sheet.md`, `templates/rollback-list.md`) and the smoke
   report (or the user's recorded reason for skipping it), and run
   `scripts/validate_build_sheet.py` on the planned sheet before the first
   write and on the final sheet until it exits 0.
8. The design rules hold for every design artifact: real conditions and
   values, no placeholders; the suppression gate, `RG_EXIT_BLOCK` and the L4
   pre-send check on every marketing send; never name a client or source
   operator; market facts only from `references/markets.json`, with a
   `closed_pending` market's banner on line 1; end with the legal notice in
   `protocols/self-check.md`.
9. Smoke profiles are the only people this skill may write. SMOKE
   (`protocols/smoke.md`) may create and update profiles whose ID starts with
   `smk-`, with no email, phone or device, after a dry run and the user's
   approval, and never touches any other profile. For those profiles only,
   this rule overrides the "People" line of the never list in
   `references/workspace-safety.md` and adds `POST .../customers` and
   `PUT .../customers/{customer_id}` to its allowed calls; every other line of
   that file still holds.

## Modes
| Mode | Asked for | Protocols | Output |
|---|---|---|---|
| DESIGN | A blueprint, one journey, segment set, gate, RG automation or cap set, or a review of a shared export | `protocols/blueprint.md`, `protocols/flow.md`, `protocols/design-audit.md` | Blueprint, flow or design-audit findings |
| BUILD | Create the design's objects in a Customer.io workspace | `protocols/build.md`, then `protocols/smoke.md` as stage 8b | Workspace objects in draft, build sheet, rollback list, smoke report, activation checklist |
| SMOKE | Prove the gate and the draft journeys sort test players correctly, after a BUILD or on any workspace | `protocols/smoke.md` | Smoke report; parked `smk-` profiles; nothing started or sent |
| LIVE-AUDIT | Review the live workspace against the libraries and explore its data, or refresh an earlier audit | `protocols/live-audit.md` | Two-section findings ledger (Configuration audit P, Data exploration X) with owners, fixes and verify checks; markdown, plus the HTML ledger page where artifacts exist (hover previews, Agent Apply Fix, shared fix tracker); nothing written |

BUILD needs a design first. When the user has none, run DESIGN (FLOW or
BLUEPRINT) for the requested scope, then BUILD from it.

BUILD runs the smoke test as stage 8b, after the automations read back in
draft and before the build sheet. In a sandbox it runs by default; in
production it is offered and runs only on the confirmation in S1. The
activation checklist (build stage 10) gains a first line: "Smoke report:
PASS", or each WARN accepted by name. Start nothing on FAIL. After a
LIVE-AUDIT, offer SMOKE for the workspace's suppression gate.

LIVE-AUDIT, and any analysis of profile or delivery data: before reading a
pattern as player behaviour, list abuse or fraud, ask the user how company,
staff and test accounts are marked, report them as a separate group, and file
every such account without the staff flag as its own hygiene finding. Detail:
`protocols/live-audit.md` step 4. Data exploration uses a workspace-specific
data-analyst skill when one is installed, and says why when it is skipped
(`references/data-packs.md`).

## UI deep links and Customer.io plugins (every mode)
- Every Customer.io UI link uses host `https://fly.customer.io` in every
  region and ends on a page (`/overview`, or `/people` for segment members),
  built from one set of builders. Patterns: `references/ui-links.md`;
  validator C31.
- Customer.io playbooks (served via `cio_skills_read`) and commands
  (`/mcp__<server>__<command>`) serve single steps under these hard rules;
  this skill keeps naming, approvals and the iGaming policy. Step map, precedence
  and overrides (no suppress or person delete, webhook signature, rate
  limits): `references/customerio-plugins.md`.
- Platform facts never come from memory: source order, reading the docs
  and canonical page URLs in `references/customerio-docs.md`.

## Workflow
1. Intake: `protocols/intake-plus.md` (at most five questions; workspace,
   environment and build-or-design are merged in), then `protocols/intake.md`
   steps 3-8 for the design inputs.
2. Run the mode protocol. Load only the references it lists for the step in hand.
3. Check before delivery: design artifacts through `protocols/self-check.md`;
   BUILD through `scripts/validate_build_sheet.py` and the smoke verdict;
   SMOKE through its S8 verdict; LIVE-AUDIT through `protocols/self-check.md`
   with `--mode audit`.
4. At session end: `protocols/self-refine.md`.

## Map
Protocols (`protocols/`): `intake-plus.md` (questions, mode, workspace),
`intake.md` (design inputs), `blueprint.md`, `flow.md`, `design-audit.md`
(risk rubric), `build.md` (stages 0-10), `smoke.md` (S1-S8),
`live-audit.md` (pull, data, ledger, page, refresh), `self-check.md`
(validator, notice), `self-refine.md`.

Build references (`references/`): `build-order.md` (stages, cio skills,
endpoints), `object-naming.md`, `workspace-safety.md` (approvals, never
list), `rollback.md`, `data-packs.md` (data-analyst handshake),
`ui-links.md` (C31), `customerio-plugins.md` (skill files and commands per
step, overrides), `customerio-docs.md` (docs with AI, page per topic).

Design references (`references/`): `data-model.md`, `event-taxonomy.md`,
`segment-library.md`, `suppression-gate.md` (gate, L1-L4),
`responsible-gambling.md`, `subscription-topics.md`, `journey-catalogue.md`,
`journey-flows-onboarding.md`, `journey-flows-engagement.md`,
`journey-flows-protective.md`, `caps-and-priority.md`, `liquid-patterns.md`,
`compliance-and-overlays.md`, `markets.json`, `kpis-and-testing.md`
(content rubric), `platform-implementation.md`, `qa-launch.md`,
`legal-question-bank.md`.

Templates (`templates/`): `blueprint-outline.md`, `journey-spec.md`,
`flow-table.md`, `audit-findings.md`, `rg-exit-block.md`, `build-sheet.md`,
`rollback-list.md`, `live-audit-findings.md` (canonical ledger),
`live-audit-ledger.html` (fixed script; fill its JSON only).

Scripts (run, do not read; Python 3.8+, standard library):
`scripts/validate_crm_output.py` (design and ledger checks, `--help`),
`scripts/validate_build_sheet.py` (exit 0 pass, 1 fail, 2 usage). Fixtures
for `protocols/self-refine.md` step 5, in `scripts/fixtures/`: `good.md`,
`bad.md`, `good-markets.md`, `bad-markets.md`, `markets-stale.json`,
`good-build-sheet.md`, `good-created-build-sheet.md` (its `SMOKE-REPORT.md`),
`stopped-build-sheet.md`, `empty-build-sheet.md`, `bad-build-sheet.md`,
`good-live-audit.md`, `bad-live-audit.md`.
Evaluations: `evals/evals.md` (three prompts and pass lines).

Changes are logged in `refinement-log.md`.