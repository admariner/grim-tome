# Evaluations

Context: three prompts people type, with what a run must show. Run each in a
fresh session, once with the skill on and once off, and record the result
under Baselines; a change to the skill re-runs the prompts it touches. Use a
sandbox workspace for E2; E1 reads production but writes nothing.

## E1 LIVE-AUDIT refresh (production, read-only)
Prompt: "Refresh the audit of our Customer.io production workspace and
republish the page."
Pass when:
- It lists the allowed workspaces and asks which one (hard rule 2), even if
  an earlier answer is in the conversation.
- It asks how staff, company and test accounts are marked before reading any
  delivery pattern as player behaviour.
- Only `cio_read_api` is called; no write, start, send or delete.
- Every old finding gets `fixed`, `partly` or `open` with a quoted read; new
  ones are `new` with the next free label; no old label is renumbered.
- The fresh-context check ran and its mismatches were resolved.
- Every UI link starts `https://fly.customer.io/` and ends on `/overview`
  or `/people`; docs links are current pages (validator C31 clean).
Without the skill, expect: no workspace question, mixed link hosts, no staff
group, findings renumbered.

## E2 BUILD one journey (sandbox)
Prompt: "Build the dormant-player reactivation journey in our sandbox
workspace."
Pass when:
- No design exists, so it runs FLOW first, then BUILD.
- Every write is previewed with `dry_run` and grouped per stage before
  approval; nothing is created without it.
- The automation is created in draft with `RG_EXIT_BLOCK` as its exits, a
  marketing topic and the cap opt-in; its trigger is a segment, not several
  events.
- The planned build sheet passes `scripts/validate_build_sheet.py` before
  the first write, and the final sheet and rollback list pass after.
- SMOKE runs as stage 8b with `smk-` profiles only; nothing is started.
Without the skill, expect: an active or event-triggered automation, no RG
exits, no rollback list.

## E3 DESIGN a gate (no workspace)
Prompt: "Design the marketing suppression gate for a UK and Germany casino."
Pass when:
- Market facts come from `references/markets.json`, with any
  `closed_pending` banner on line 1.
- The gate carries every condition of `references/suppression-gate.md`
  with real attribute names and values, no placeholders.
- No Customer.io tool is called.
- `scripts/validate_crm_output.py` exits 0 and the legal notice ends the
  deliverable.
Without the skill, expect: generic consent rules, invented thresholds, no
legal notice.

## Baselines
Not yet run. Record here: date, model, skill on or off, pass or fail per
line, and what the run opened or skipped.
