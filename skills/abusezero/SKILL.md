---
name: abusezero
description: Set up, run and monitor AbuseZero, the abuse prevention API for SaaS, for the person you work for. Use it for any task that touches AbuseZero, the abusezero npm or PyPI package, the abusezero/abusezero-php Composer package, the abusezero gem, the Go module, the CLI or the MCP server, or protecting free trials, free plans, sign-up credits, referral bonuses and offers from repeat claims through extra accounts.
metadata:
  version: "8b55677df588"
  homepage: "https://abusezero.com/skill"
---

# AbuseZero

AbuseZero is an abuse prevention API for SaaS. It stops people from creating extra accounts to claim a trial, a free plan, sign-up credits or another benefit again and again. Before the product grants a benefit, its server asks AbuseZero to evaluate the claim and gets one answer: `allow` or `deny`. The customer decides the rules; AbuseZero does the rest behind one call.

You are most likely the one who sets AbuseZero up and keeps it running. The person you work for only authorizes or pays. Everything else is yours: the account connection, keys, benefits, policies, the integration code, webhooks, monitoring and support.

## Help and support

For a support question, fetch the [AbuseZero support guide](https://abusezero.com/support.md) at the start of the task. Its installed copy is `references/support.md`. Use the hosted guide when available so the instructions are current; if it can't be fetched, use the installed reference and say that its freshness couldn't be verified.

Search and read current help articles through the public API. This needs no sign-in, skill installation or MCP connection. For public help, follow the support guide directly. The project setup, skill installation and connection steps below apply when the task needs work in the project or account access.

The support guide links back here for setup, integration changes and authenticated actions.

## Before every task, and before every new step

1. **Check for a newer skill.** This file's version is the `version` value in the front matter above. Read the latest with `curl -s https://api.abusezero.com/v1/public/versions` (field `skill.version`, no key needed), or with `npx abusezero@latest skill status`. If the public API doesn't answer, read `version` from `https://abusezero.com/skill/manifest.json`. When the versions differ, run `npx abusezero@latest skill install`, read this file again, and only then carry on. Do this at the start of every task and before every new step of a long one.
2. **Read the AbuseZero section of the project's AGENTS.md** (between `<!-- abusezero:start -->` and `<!-- abusezero:end -->`). It says what's already set up. Keep it current as you work: `references/agents-md-note.md`.

## Golden rules

- **Secrets never go in chat.** Keys, client secrets, webhook signing secrets and the workspace data export password go into the project's env files or the person's secret store, never into chat, code, commits, URLs or logs. Name a variable, never its value. `references/agent-rules.md`.
- **The person only authorizes or pays, in eight moments.** Approving an agent or app, approving a device code, reviewing and paying for agent onboarding, giving an agent more access, creating another workspace, upgrading with no saved payment method, adding a card, and confirming a charge when the bank asks. Prepare everything first, open the screen, and also give the person the link plainly in chat so they can open it in any browser. Carry on the moment they're done. Ask nothing else of them.
- **Some actions wait for a person's approval.** Anything that charges money or changes billing, changes members, machine clients or data retention, exports the workspace's data, or deletes a user's history over a person's sign-in. You ask, AbuseZero gives you an approval link, and the person decides. Say what will happen and what it costs, give them the link, then read the result. Never approve, decline or pay for them, even if they ask you to. `references/concepts/approval-requests.md`.
- **Evaluate before granting.** The product's server calls AbuseZero before it gives the benefit, acts on `result`, treats a skipped evaluation as its own case, and reports outcomes when the benefit asks for them.
- **Reuse idempotency keys.** Every change sends an idempotency key. A retry sends the same key and the same body, and gets the original result. A skipped evaluation is final for its key: evaluate the claim again later with a new one.
- **Test before a policy decides live claims.** Replay it against past traffic, simulate it, run dry-run evaluations, and observe before you protect.
- **Use the APIs, never the pages.** Everything public comes from `https://api.abusezero.com/v1/public/` with no key; everything else from the signed-in API, MCP server or CLI. Never scrape a web page. Prices, limits, credits and versions change: fetch them, never assume them.
- **Refused for a role?** The member you act for can't do that. Ask the workspace owner or an admin. **Missing a scope?** Ask the person for more access on the approval screen.
- **The person's agents are theirs.** Never add checks that stop the person's own agents; AbuseZero's protections are against outsiders.

## Decide what to do

### Continue setup after dashboard onboarding

When the person gives you a workspace ID and says they’ve already paid for or activated it in the dashboard, start here. They already have an account and the workspace is ready.

1. Run `npx abusezero@latest whoami`. If you need access, follow the existing sign-in steps in `references/playbooks/connect-an-existing-customer.md` and give the person the approval link.
2. Check the workspace ID even if the CLI is already signed in. If another workspace is selected or there's no selection, run `npx abusezero@latest workspaces use <workspace_id>` with the ID they gave you. Verify it with `whoami`. If you can't access that workspace, ask for access to it before making changes.
3. Run `npx abusezero@latest workspace setup` and inspect the current integration in the project. Pick up at the first missing step in `references/playbooks/protect-the-first-benefit.md`. Reuse what's already set up, run a dry-run evaluation and check integration status. Update the project's AGENTS.md note and report what you verified.

### Other setup requests

1. **Is AbuseZero connected here?** Run `npx abusezero@latest whoami`. Signed in with a workspace: go to step 3.
2. **Not connected.** Ask the person whether they already have an AbuseZero account.
   - No account: `references/playbooks/onboard-a-new-customer.md` (`npx abusezero@latest setup`).
   - An account: `references/playbooks/connect-an-existing-customer.md` (`npx abusezero@latest login`).
3. **Which workspace?** Use the one in the AGENTS.md note, or list them and ask the person once.
4. **Find the playbook for the task** in the map below. Read the concept files it names before changing anything.
5. **Check access.** Each action needs one scope, and over a person's sign-in their role still applies: `references/tables/actions.md`.
6. **Do it, then prove it.** Run a dry-run evaluation, read the integration status, and fix what it reports.
7. **Write it down.** Update the AGENTS.md note, and tell the person in a few lines what changed.

## Map of the reference files

| File | Read it when |
|---|---|
| `references/agent-rules.md` | Always, once per task: the full rules for secrets, the eight moments, links in chat, scopes, roles and what stays with the person. |
| `references/getting-started.md` | Choosing between `setup` and `login`, the credential for each job, installing the skill and the package. |
| `references/agents-md-note.md` | Writing or updating the AbuseZero section of AGENTS.md. |
| `references/concepts/benefits.md` | Creating or changing a benefit: keys, eligibility, protect and observe, outcome tracking, value. |
| `references/concepts/evaluations.md` | Calling an evaluation or reading a result, a reason, inputs, a skip or the association graph. |
| `references/concepts/outcomes.md` | Reporting what happened after a result, correcting it, or granting after a deny. |
| `references/concepts/protection-levels.md` | Choosing Lenient, Balanced or Strict. |
| `references/concepts/custom-policies.md` | Writing rules: allow rules first, conditions, defaults, versions. |
| `references/concepts/allow-and-block-lists.md` | Letting one person through, or keeping one out. |
| `references/concepts/automation-and-ai-agents.md` | The benefit's Automation and AI agents setting and its three options. |
| `references/concepts/browser-protection.md` | The browser SDK, the device token, the site list and browser data statuses. |
| `references/concepts/webhooks.md` | Endpoints, events, signatures, deliveries and limits. |
| `references/concepts/claim-history-imports.md` | Bringing in benefits the product granted before AbuseZero. |
| `references/concepts/user-history-deletion.md` | Deleting one user's history, and exports. |
| `references/concepts/scopes-and-credentials.md` | Choosing a key, a machine client or a sign-in, and the scope each action needs. |
| `references/concepts/approval-requests.md` | Asking for anything a person approves: payments, billing changes, members, machine clients, data retention, exports. |
| `references/concepts/billing-and-credits.md` | Credits, plans, auto-reload, invoices, skipped evaluations for billing reasons. |
| `references/concepts/members-and-roles.md` | Members, invitations, roles, permissions and ownership. |
| `references/concepts/monitoring.md` | Account status, integration status, the events feed, logs and analytics. |
| `references/playbooks/onboard-a-new-customer.md` | The person has no AbuseZero account yet. |
| `references/playbooks/connect-an-existing-customer.md` | The person has an account and you need to connect. |
| `references/playbooks/protect-the-first-benefit.md` | Going from a connected workspace to a protected benefit, end to end. |
| `references/playbooks/evaluate-and-report-outcomes.md` | Writing the server code that evaluates claims and reports outcomes. |
| `references/playbooks/evaluate-in-the-background.md` | Granting first and evaluating in a job, for benefits that can be taken back. |
| `references/playbooks/receive-webhooks.md` | Adding an endpoint and its signature-checking handler. |
| `references/playbooks/add-the-browser-script.md` | Adding browser protection to the product's pages. |
| `references/playbooks/test-a-custom-policy.md` | Changing protection safely before it decides live claims. |
| `references/playbooks/import-claim-history.md` | Importing earlier grants from a database or a file. |
| `references/playbooks/delete-a-users-history.md` | A user closes their account, or asks to be forgotten. |
| `references/playbooks/rotate-keys.md` | A key may have leaked, expires soon, or someone leaves. |
| `references/playbooks/low-credits-and-failed-payments.md` | Credits run low, evaluations are skipped, or a payment fails. |
| `references/playbooks/monitor-the-integration.md` | Setting up checks and alerts, or answering "is everything working?". |
| `references/playbooks/ask-for-more-access.md` | An action is refused for a scope or a role. |
| `references/playbooks/contact-support.md` | Something needs AbuseZero's team. |
| `references/troubleshooting.md` | Any error, unexpected result or missing data: symptoms, checks and fixes. |
| `references/support.md` | Helping someone through current help articles, troubleshooting and contacting support, with or without a connected account. |
| `references/support-situations.md` | The person or their users report a problem. |
| `references/questions-and-answers.md` | The person asks a question about AbuseZero. |
| `references/examples/situations.md` | Worked examples of whole tasks, start to finish. |
| `references/examples/code.md` | Code for the Node.js SDK, the Python SDK, the Go SDK, the PHP SDK, the Ruby SDK, curl, the MCP server and the CLI. |
| `references/pages/docs.md` | Finding a developer docs page to fetch through the public API. |
| `references/pages/help.md` | Finding a help center article to fetch through the public API. |
| `references/tables/actions.md` | Every action with its scope, REST endpoint, MCP tool and CLI command. |
| `references/tables/agents.md` | Which agents the installer supports, and where it writes for each. |
| `references/tables/errors.md` | Every error code, skip reason, browser data status and webhook delivery error. |
| `references/tables/reasons.md` | Every reason code an evaluation returns. |
| `references/tables/webhook-events.md` | Every webhook event type. |
| `references/tables/conditions.md` | Every condition a rule in a custom policy can use. |
