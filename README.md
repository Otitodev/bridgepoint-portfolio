# Bridgepoint Portfolio

Two AI/automation projects built around the same fictional company —
**Bridgepoint Commercial Realty**, a mid-size commercial real estate brokerage
with 80 staff across Leasing, Property Management, and Client Relations.

Both projects target real pain points the team would have, both ship with
working artifacts you can inspect and run.

---

## 1. n8n Weekly Ops Report

> [`/n8n-ops-report`](./n8n-ops-report)

**The problem.** Every Friday the Property Management director manually pulls
data from three Google Sheets — open maintenance tickets, tenant satisfaction
scores, and lease expiry dates — pastes it into a doc, writes a summary, and
sends it to the partners. Takes 2 hours every week.

**The solution.** A scheduled n8n workflow that runs every Friday at 7AM EST:

```
Schedule (Fri 07:00 ET)
  → Read Maintenance Tickets sheet
  → Read Tenant Satisfaction sheet
  → Read Lease Expiries sheet
  → Code node: filter urgent items, low scores, uncontacted renewals
  → Claude API: generate formatted leadership summary
  → Slack: post to #leadership-weekly
```

The Claude prompt flags anything > 7 days open or High priority, satisfaction
scores below 4.0, and lease renewals not yet contacted or still in discussion —
then ends with a 3-item action list for the team.

**Stack:** n8n · Claude (Sonnet 4.6) · Google Sheets · Slack

**Artifacts in this repo:**
- [`workflow.json`](./n8n-ops-report/workflow.json) — importable n8n workflow
- [`sheets/*.csv`](./n8n-ops-report/sheets) — seed data for the three sheet tabs
- [`screenshots/`](./n8n-ops-report/screenshots) — workflow canvas, execution log, Slack output

### Setup

1. Create a Google Sheet called `Bridgepoint Weekly Ops Data` with three tabs (`Maintenance Tickets`, `Tenant Satisfaction`, `Lease Expiries`) and import the matching CSV into each
2. Create credentials in n8n: Google Sheets OAuth2, Slack OAuth2, and a Header Auth credential named `x-api-key` with your Anthropic API key
3. Import `workflow.json`, paste your Sheet ID into the three sheet nodes (Document → By ID), select the credentials, set the Slack channel
4. Execute the workflow once manually, confirm the Slack message lands, then toggle Active

---

## 2. Claude Project — Leasing Assistant

> [`/claude-project`](./claude-project)

**The problem.** The leasing team spends 5–7 hours a week drafting tenant
outreach emails, summarising property inspection reports, and preparing offer
comparison summaries for clients evaluating multiple properties. Everything
done manually from scratch.

**The solution.** A Claude Project — `Bridgepoint Leasing Assistant` — with
custom instructions, a property knowledge base, and pre-built artifact
templates that turn a 45-minute task into a 3-minute one.

**Artifacts in this repo:**
- [`system-prompt.md`](./claude-project/system-prompt.md) — custom instructions enforcing brand voice and formatting rules
- [`kb/`](./claude-project/kb) — three knowledge base documents (property portfolio, communication standards, lease terms)
- [`demo-prompts.md`](./claude-project/demo-prompts.md) — the three prompts that produce the saved artifact templates

### Setup

1. Create a new Claude Project at https://claude.ai/projects
2. Paste `system-prompt.md` into the custom instructions panel
3. Upload all three files from `kb/` to the project knowledge
4. Run each prompt in `demo-prompts.md` and save each output as a project artifact

---

## Why these two

Together they cover the two most common shapes of AI work that mid-size
operations teams ask for:

1. **A workflow that runs without anyone touching it** (n8n + Claude API)
2. **A workspace anyone on the team can use without prompt-engineering it themselves** (Claude Projects)

Both ship with the same fictional company so the portfolio tells a coherent
story rather than reading as two disconnected demos.

— [otito.site](https://otito.site)
