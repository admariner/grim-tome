# Customer.io docs for agents

Context: how this skill reads Customer.io's documentation, and the canonical
page for every topic it cites. Source: docs.customer.io/ai/use-docs-with-ai/
and the docs' own `llms.txt` indexes. Open it when a step needs a platform
fact that the live Customer.io skills (`cio_skills_read`) do not settle, when
a mechanic is marked "(verify in workspace)", and when a deliverable cites
docs.

## Contents
- Where a platform fact comes from
- How to read the docs
- Canonical pages by topic
- API specs
- Citing docs in deliverables

## Where a platform fact comes from
In this order; stop at the first that answers:
1. The live Customer.io skills (`cio_skills_read`): scoped to the account's
   plan and to the MCP's real behaviour, including its silent failures.
2. `cio_schema` for a resource's fields and paths.
3. The docs page in Markdown (below), for product behaviour, UI settings and
   limits the skills do not cover.
4. The OpenAPI spec, for exact request and response fields of an API this
   skill does not call through the MCP (Track, Pipelines, webhooks).
Never state a Customer.io behaviour from memory. When the docs and a live
skill disagree, the live skill wins for API calls and the docs win for what
the user sees in the UI; record the conflict in the deliverable. A mechanic
marked "(verify in workspace)" in `references/build-order.md` stays marked
until a GET in the workspace shows it, whatever the docs say.

## How to read the docs
- Start from the index, not a guessed path: https://docs.customer.io/llms.txt
  lists five section indexes, each naming every page in it:
  `https://docs.customer.io/{ai,get-started,integrations,messaging,accounts}/llms.txt`.
  Pages move (the old `/journeys/...` and `/api/...` paths now redirect), so
  find the page in its section index.
- Read a page as Markdown: add `.md` to its URL
  (`.../messaging/send/automations/exit-conditions.md`). Markdown carries the
  content of every tab and the heading hierarchy in fewer tokens. A request
  with `Accept: text/markdown` returns the same.
- Tabbed pages (one tab per language, platform or database) take
  `?tab=<name>`, repeatable for several tab groups; the tab names are listed
  at the top of the page's Markdown.
- A page that does not exist answers `Accept: application/json` with a
  structured error and links back to the indexes: go back to the section
  index instead of guessing again.
- `https://docs.customer.io/llms-full.txt` is the whole site in one file. It
  is very large; use a section index first and the full file only to search
  for a term the indexes do not name.
- Fetch with the web-fetch tool. The workspace shell usually cannot reach
  docs.customer.io (the egress allowlist refuses it); do not retry through
  curl or another route.
- Not every page has a Markdown version ("most" do). If `.md` fails, read
  the HTML page.

## Canonical pages by topic
Read the `.md`; cite the page URL (the same path without `.md`, ending in
`/`).

| Topic | Page (append `.md` to read) | Used by |
|---|---|---|
| Automation concepts and settings | https://docs.customer.io/messaging/send/automations/overview/ | live-audit, build stage 8 |
| Exit conditions | https://docs.customer.io/messaging/send/automations/exit-conditions/ | RG exit block, live-audit |
| Automation states | https://docs.customer.io/messaging/send/automations/statuses/ | rollback, activation checklist |
| Draft mode for live automations | https://docs.customer.io/messaging/send/automations/edit-live/draft-mode/ | build on a running automation |
| Grace periods (entry timing) | https://docs.customer.io/messaging/send/automations/grace-periods/ | journey triggers |
| Wait Until | https://docs.customer.io/messaging/send/workflows/delays/wait-until/ | timeout check |
| Time window | https://docs.customer.io/messaging/send/workflows/delays/delivery-window/ | send-time rules |
| True/false branches | https://docs.customer.io/messaging/send/workflows/branches/true-false/ | journey flows |
| Conditions on messages and delays | https://docs.customer.io/messaging/send/workflows/action-conditions/ | L4 pre-send check |
| Webhook action (send and receive data) | https://docs.customer.io/messaging/send/workflows/webhooks/action/ | verify endpoint, counters |
| Reusable webhooks | https://docs.customer.io/messaging/send/workflows/webhooks/manager/ | webhook stage |
| Message frequency limits | https://docs.customer.io/messaging/send/message-limits/overview/ | caps |
| Set up frequency limits | https://docs.customer.io/messaging/send/message-limits/set-up-message-limits/ | caps, live-audit |
| Messages blocked by a limit | https://docs.customer.io/messaging/send/message-limits/review-message-limits/ | live-audit X findings |
| Broadcasts | https://docs.customer.io/messaging/send/broadcasts/overview/ | live-audit |
| API-triggered broadcasts | https://docs.customer.io/messaging/send/broadcasts/api-triggered-broadcasts/ | rate limits |
| How segments work | https://docs.customer.io/messaging/segmentation/segments/ | gate, segment library |
| Data-driven segments | https://docs.customer.io/messaging/segmentation/data-driven-segments/ | gate, segment library |
| Manual segments | https://docs.customer.io/messaging/segmentation/manual-segments/ | smoke profiles |
| Consent and subscription topics | https://docs.customer.io/messaging/channels/subscriptions/overview/ | topics |
| Subscription center | https://docs.customer.io/messaging/channels/subscriptions/center/ | topics |
| Global unsubscribes | https://docs.customer.io/messaging/channels/subscriptions/unsubscribes/ | topics, gate |
| Email suppression lists | https://docs.customer.io/messaging/channels/email/deliverability/esp-suppression/ | bounces, live-audit |
| Delete or suppress people | https://docs.customer.io/messaging/people/manage/deleting-users/ | why hard rule 1 forbids `suppress` |
| Deliverability best practices | https://docs.customer.io/messaging/channels/email/deliverability/best-practices/ | workspace health |
| Domain authentication | https://docs.customer.io/messaging/channels/email/deliverability/authentication/ | workspace health |
| Deliverability metrics | https://docs.customer.io/messaging/metrics/deliverability-metrics/ | live-audit X findings |
| Liquid | https://docs.customer.io/messaging/liquid/using-liquid/ | liquid patterns |
| Snippets | https://docs.customer.io/messaging/liquid/snippets/ | liquid patterns |
| Cohort tests | https://docs.customer.io/messaging/send/recipes/cohort-testing/ | KPIs and testing |
| Which API to call | https://docs.customer.io/integrations/api/customerio-apis/ | backend hand-offs |
| Track API | https://docs.customer.io/integrations/api/track/ | identify sync |
| Track: add or update a person | https://docs.customer.io/integrations/api/track/tag/track-customers/identify/ | identify sync |
| Track: merge people | https://docs.customer.io/integrations/api/track/tag/track-customers/merge/ | merge rule (backend only) |
| App API | https://docs.customer.io/integrations/api/app/ | MCP reads |
| Account region | https://docs.customer.io/integrations/api/track/tag/trackregion/ | region check |
| Getting data in | https://docs.customer.io/integrations/data-in/getting-started/ | data model |
| Identify spec (Pipelines) | https://docs.customer.io/integrations/data-in/source-spec/identify-spec/ | data model |
| Reporting webhooks (connection) | https://docs.customer.io/integrations/data-out/connections/webhooks/ | counter service |
| Reporting webhooks (API, signature) | https://docs.customer.io/integrations/api/webhooks/ | signature rule |
| Customer.io MCP | https://docs.customer.io/ai/mcp/get-started/ | MCP setup |
| MCP tool changes | https://docs.customer.io/ai/mcp/mcp-migration/ | when a cio_* tool name changes |
| Customer.io plugin for Claude | https://docs.customer.io/ai/plugins/claude/ | references/customerio-plugins.md |

A topic missing here: find it in the section index, then add the row.

## API specs
OpenAPI 3.0 JSON; read the operation you need, not the whole file.
- App API: https://docs.customer.io/files/journeys-app.json
- Track API: https://docs.customer.io/files/journeys-track.json
- Pipelines API: https://docs.customer.io/files/pipelines.json
- Reporting webhooks: https://docs.customer.io/files/journeys-webhooks.json
- Design Studio API: https://docs.customer.io/files/design-studio.json
- All APIs: https://docs.customer.io/openapi.json

## Citing docs in deliverables
- Cite the page URL from the table (no `.md`, trailing `/`); never a
  `/journeys/...` or `/api/...` path, which only redirect. The validator
  checks this as C31.
- Cite only docs.customer.io pages for Customer.io behaviour; a market or
  legal fact comes from `references/markets.json` and counsel, never from
  vendor docs.
- When an owner step depends on a docs fact, link the page in that finding's
  Docs line so the owner can check it themselves.
