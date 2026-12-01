# Customer.io plugins

Context: which Customer.io playbook or command serves which step, and where
this skill overrides them. Open it before loading any Customer.io skill.

How the official plugin works (customerio plugin 1.2.0,
github.com/customerio/claude-plugin): it ships one thin skill, `customerio`,
which connects the MCP server, handles signup and then hands over to
`cio_prime`. The playbooks live on the MCP server and are read with
`cio_skills_read`, so they change with the product without a plugin release.
The skills `customerio-journeys`, `customerio-design-studio`,
`customerio-pipelines` and `customerio-sdk` and the `/customerio:*` commands
of plugin 1.1 are gone; never route to them. The four commands are now MCP
prompts, typed `/mcp__<server>__<command>`, where `<server>` is the
Customer.io server's name in this session (`customerio` from the plugin,
`mcp-eu_customer_io` for the EU connector): campaign-report, build-segment,
draft-email, workspace-health.

Server skills (from `cio_prime`, scoped to the account's plan): `fly-api`
(automations, broadcasts, profiles, segments, caps, webhooks, settings),
`recipes` (analysis, health, failures, Liquid), `design-studio` (emails),
`cdp-api` (Pipelines), `cio` (CLI, web and backend integration),
`mobile-sdk`. Read the file a step names, not the whole skill; if a named
file is missing from `cio_skills_list`, say so and stop that step.

Precedence: these hard rules, then this skill's protocols, then the live
Customer.io skills (`cio_skills_read`), then the official plugin's
`customerio` skill, then the community `customerio-pack` (generic SaaS,
`customerio-node` code, not RG-aware). Load a playbook or command only for
the step it serves here; this skill keeps naming, approvals and the iGaming
policy.

| Step | Live skill file or command | This skill adds |
|---|---|---|
| First call, any workspace mode | plugin skill `customerio`: `cio_prime` first, one Customer.io MCP server only, OAuth, never handle keys | Workspace chosen every run (rule 2); use whichever server the session has |
| BUILD 0, LIVE-AUDIT 1 | `workspace-health` (recipes/diagnosing_workspace_health.md, fly-api/deliverability.md, fly-api/pipeline_health.md), read-only | BUILD reads headings unless an alert fires; LIVE-AUDIT files alerts as P findings |
| BUILD 4-5 | `build-segment` steps 2-3 (fly-api/segments.md, fly-api/segment_conditions.md; names exist); fly-api/segment_lookback.md before any event condition with `within: 0` or over 30 days | SEG_ name, find by name, allowance check, one preview and approval per stage, not per segment; on a capped plan never shorten a gate window yourself: stop and ask, because a shorter window changes who is suppressed |
| BUILD 8, Agent Apply Fix | fly-api (automations.md and the files `references/build-order.md` names per stage) | Hard rule 1 (no delete, no state change) |
| LIVE-AUDIT 2, broadcasts | fly-api/broadcast_review.md (full reads: `protocols/live-audit.md` step 2) | Gate, topic and cap checks of `protocols/live-audit.md` step 5 |
| LIVE-AUDIT 2, automations | fly-api/automation_review.md, fly-api/llm_actions.md when a workflow holds an `llm_action` | RG exits, gate, topic, cap; generated copy is a finding (live-audit step 5) |
| LIVE-AUDIT 2b | `campaign-report` (recipes/analyzing_automations.md, fly-api/automation_metrics.md) per running automation and sent broadcast | X findings; staff and test accounts apart; date range stated |
| People reads that return 422 | fly-api/people_filter_violations.md | Fix only the named nodes, retry once, then stop; never swap in a similar-looking attribute |
| Journey emails, on request | `draft-email`, design-studio (email_patterns.md, email_review.md, email_accessibility.md) | Draft only, never publish or wire; content rubric (`references/kpis-and-testing.md`), market overlays, RG line, offer terms, topic unsubscribe |
| Data in | cdp-api (sources.md, journeys_integrations.md), cio (integration_backend.md), mobile-sdk | Attributes and events from `references/data-model.md` and `references/event-taxonomy.md` |
| Backend hand-offs (owner Backend Engineer) | customerio-pack: known-pitfalls, webhooks-events, security-basics, rate-limits, reliability-patterns, multi-env-setup, prod-checklist | Cited in owner steps with the overrides below; never run against a workspace |
| Send, webhook or 4xx troubleshooting | customerio-pack: common-errors, advanced-troubleshooting, debug-bundle; recipes/diagnosing_a_failure.md | Back here when the fix touches gate, exits, caps or topics |

The other customerio-pack skills are engineering references for the
operator's developers; their tests use a sandbox workspace and synthetic
profiles, never production players. Where a plugin says otherwise, these win:
- No `suppress`, `destroy`, merge or delete of a person: not for bounces
  (webhooks-events; the workspace already suppresses hard bounces, so record
  `email_bounced` only), not for inactive profiles (cost-tuning), not for
  erasure requests (security-basics; route them to compliance, because RG and
  AML records carry licence retention duties). A merge must keep the
  strictest RG values, so it belongs to the backend.
- Reporting-webhook signature: HMAC-SHA256 with the signing secret over
  `v0:<X-CIO-Timestamp>:<raw body>`, compared with `X-CIO-Signature`
  (https://docs.customer.io/integrations/api/webhooks/). The pack hashes the body
  alone and rejects valid deliveries; confirm hex or base64 on a test delivery.
- Rate limits are those in `references/platform-implementation.md`, not the
  pack's ~100 per second estimate.
- Test sends and broadcast triggers (prod-checklist) belong to the user;
  SMOKE (`protocols/smoke.md`) proves the gate without sending, and does not
  replace the QA matrix in `references/qa-launch.md`.
- `cio_delete_api`, allowed after a dry run by the live `fly-api` skill and
  the plugin's `customerio` skill, is never called (rule 1).
- A send (`update_type: "schedule"` with `send`) fires at once and overwrites
  a pending schedule (fly-api/broadcast_review.md): it belongs to the user,
  never to Agent Apply Fix.
- Live edits: a write to a running automation or a sent broadcast can answer
  `428 capability_required` (request exactly the scopes it names, then rerun
  in the same turn) or `403 agent_editing_disabled` (the account's "Edit live
  data" is off: do not retry; hand the change to the CRM Manager as owner
  steps).
- A broadcast recipients update must send all four booleans
  (`send_percentage`, `send_to_unsubscribed`, `deduped`,
  `use_message_limits`) and the existing `subscription_topic_id`; an
  omitted topic is cleared, which would strip the marketing topic.

