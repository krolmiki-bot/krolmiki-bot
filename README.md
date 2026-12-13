# AI in finance operations · practical AI implementation

I study Finance and Accounting at SGH Warsaw School of Economics and work in global customer support at an online brokerage (200+ customer cases a week). I build small AI tools for finance and back-office work where **a person stays accountable for the decision**: the AI checks, cites or proposes; a human approves.

Each repo below is a runnable prototype on synthetic or public data (agent-factory: anonymized numbers from one private project), with frozen data, measured results and its limits written down.

## Pinned work

| Repo | Problem it solves | Measured result |
|---|---|---|
| **[invoice-triage](https://github.com/krolmiki-bot/invoice-triage)** | An accounting office checks every client invoice (XML / PDF) by hand before posting. | **0 of 80** deliberately broken test invoices marked "ready to post" (synthetic data). Correct ones: 100 of 100 XML and 45 of 48 easy PDFs pass straight through; harder PDFs all go to a person with a reason in Polish. |
| **[cited-rag](https://github.com/krolmiki-bot/cited-rag)** | Housing-law questions get vague answers with no source. | The correct article in the top 5 for **29 of 32** test questions (Hit@5); 5 of 8 questions that should be refused were refused. Known weak spot, measured: everyday wording (11 of 30 valid questions refused). |
| **[approval-first-crm](https://github.com/krolmiki-bot/approval-first-crm)** | Sales notes and emails need to update the CRM, but an AI must not write on its own. | **0** wrong writes reach the CRM in the offline test (synthetic data, simulated reviewer): the AI only proposes, a person approves one exact version, every change has an audit trail. |
| **[agent-factory](https://github.com/krolmiki-bot/agent-factory)** | Changes written by AI agents get merged with no proof of what was checked first or which version was approved. | Refuses to record a merge until the same version passed a red-then-green check and two reviewers. On one private project: **66 of 112** merged PRs passed the first AI review without findings; median 0.9 h from opening to merge (selected PRs, no control group). |

Every number has a `make` command that reproduces it.

## How I work

- I start from the business process: who does the task today, what goes wrong, what "done" means.
- I write acceptance criteria and freeze the test set before measuring. Where I looked at results and then changed the code, the repo says so (invoice-triage, round C2).
- I build with AI coding agents (Claude Code, Codex) and check them with tests, stage gates and independent agent reviews. Each repo says plainly what a person did and what the agents did ("Who did what").
- Human approval, audit trail, cost limits and no client data in the repo are part of the design, not an add-on.

## Focus

AI for finance and accounting back offices (invoices, KSeF, documents, CRM) · AI implementation and process automation in companies.

**Tools:** Claude Code · Codex · Claude API · MCP · Python · Salesforce · Power BI · Excel · Jira · Notion

**Languages:** Polish (native) · English (C1) · German (A2/B1)

**Open to:** AI implementation roles and small paid projects that turn a manual document check into a reviewed, measured workflow.

Warsaw, Poland
