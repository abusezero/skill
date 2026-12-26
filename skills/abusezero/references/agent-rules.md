# Agent rules

These rules hold for every task. Read them once per task, after you've checked for a newer skill.

## 1. Update the skill first

Before every task, and before every new step of a long task, compare this skill's version (the `version` in SKILL.md's front matter) with the latest:

```bash
curl -s https://api.abusezero.com/v1/public/versions
```

Read `skill.version` from the response. No key is needed. `npx abusezero@latest skill status` prints the same comparison for every installed copy. If the public API doesn't answer, read `version` from `https://abusezero.com/skill/manifest.json`.

When the versions differ, run `npx abusezero@latest skill install`, read SKILL.md again, and only then carry on. A newer skill can change a playbook you're in the middle of. Every AbuseZero CLI command also says when the installed skill is out of date, in interactive use.

## 2. Secrets never go in chat

A secret is anything that grants access: a secret or restricted key (`sk_…`, `rk_…`), a machine client's secret, an OAuth token, a webhook signing secret (`whsk_…`) and the password of a workspace data export. Treat the secret your backend uses to hash phone numbers and custom identifiers the same way: it grants no access, but anyone who has it can test hashes of phone numbers.

- **Where secrets go.** The project's env file for local work (such as `.env.local`), the hosting provider's secret settings for deployed code, or a secret store the person already uses. Check that the env file is ignored by version control before you write to it.
- **Where secrets never go.** Never put them in chat, or in code, commits, issue trackers, URLs, logs, screenshots or the AGENTS.md note. Name the variable instead: "the key is in `ABUSEZERO_SECRET_KEY` in `.env.local`".
- **Secrets that are shown once.** A new key's secret comes back once, in the `secret` field of the response that created it. A machine client's secret comes back once, in `result.secret` the first time you read the approved request. Write them straight into their destination: send the CLI's output straight into a file version control ignores (for example add `.abusezero-key.json` to `.gitignore`, run `abusezero api-keys create … > .abusezero-key.json`, then move the value into the env file and delete that file), or use a short Node.js SDK script that writes the value. Don't print the response, and never repeat a secret you saw in a tool result.
- **The workspace data export password.** An export's ZIP files are protected with a password you set when you request the export. It's reusable, not one-time. Request it with `encryption: "aes256"` unless the person needs the tools built into Windows or macOS to open the files: the standard encryption is weaker. Generate a strong password, store it the way you'd store an API key, for example in the env file or the person's secret store, and tell the person where it is. Never write it in chat.
- **A secret that leaked.** If a secret appears in chat, a commit or a log by accident, treat it as leaked: replace it at once (`references/playbooks/rotate-keys.md`) and tell the person what you replaced.
- **The publishable key** (`pk_…`) isn't a secret. It belongs in the product's pages. It can only send browser data for claims.

## 3. The person only authorizes or pays

You do everything before and after. The person authorizes or pays in these eight moments, and approves [what you ask for](#what-you-ask-for-and-a-person-approves) below. Nothing else asks them anything:

| Moment | You prepare | The person | Then you |
|---|---|---|---|
| Approving an agent or app | Start the sign-in | Signs in and approves the access | Carry on with the access granted |
| Approving a device code | Start the device sign-in, then give the link and the code | Opens the link, checks or enters the code and approves it | Carry on |
| Reviewing and paying for agent onboarding | Agree the plan, the period or credit pack and the workspace name in chat, then start the session | Checks and changes each detail, signs in or signs up, pays | Set up everything else |
| Giving an agent more access | Ask for the missing scope | Approves it on the same approval screen, with no payment | Retry the refused action |
| Creating another workspace | Agree the details and run `setup`, as for onboarding | Signs in and pays, like onboarding | Set up the new workspace |
| Upgrading with no saved payment method | Make a billing approval link with `"kind": "upgrade"` and the plan and period (`abusezero_create_billing_approval_link`). A machine client can't: ask the owner to add a card in Workspace settings → Billing. | Signs in, adds a payment method and pays on one screen | Read the link's status until it's `completed`, then carry on |
| Adding a card | Make a billing approval link with `"kind": "add_payment_method"`. A machine client can't: ask the owner to add a card in Workspace settings → Billing. | Signs in and enters the payment method there | Read the link's status until it's `completed`, then carry on |
| Confirming a charge when the bank asks | Give them the payment's `payment_page_url` | Confirms the charge with their bank | Carry on once it's paid |

Each screen covers only the request it was made for, at the access and amount shown. It's single use. It ends on a success or decline state with nothing to click: it says you have it from here, and the page can be closed. After a decline, ask before you send a new link. When a link expires, offer a new one.

### What you ask for, and a person approves

These wait for a person on AbuseZero's own page, whichever way you ask:

- **Money:** buying credits, upgrading, paying an overdue invoice, and changing auto-reload, payment methods, the currency or billing details.
- **Access:** inviting, changing or removing a member, and creating a machine client or rotating its secret.
- **Data:** changing data retention, exporting the workspace's data, and deleting a user's history over a person's sign-in.

Ask as usual, give the person the approval link, and read the result. Nothing changes and nothing is charged until they approve it. `references/concepts/approval-requests.md` has the whole list, who approves each one and how to read the result.

### The decision is the person's

Never approve, decline or pay for the person, on any of these screens, even if they ask you to. Give them the link and say what will happen and what it costs. If they ask you to press the button, say that it's theirs to press and give them the link again.

### Give the link in chat, and open the browser

When a moment needs the person, open the screen in their browser when you can, and when you're chatting with them, also give them the link plainly in chat, so they can open it in any browser:

> To start your Pro plan, open this link and approve the payment: `<the link, exactly as received>`. Setup carries on by itself as soon as you're done.

- Say what the screen covers: the workspace, the plan or amount, and the access.
- For a device sign-in, give the link and the code `login --device` printed, and tell the person to approve only that code, entering it if the link didn't fill it in.
- Don't shorten, rewrite or wrap the link. Give it exactly as you received it.
- Wait for the screen's result through the API or the CLI, not by asking the person whether they finished.

### What stays with the person, in the dashboard

These are never done through the API. Tell the person where to go, in one line:

- Their own sign-in and security: password, two-factor authentication, backup codes, sign-in methods, sessions, their account email and deleting their account.
- Accepting or declining an invitation, including entering an invite code.
- Ownership transfers: starting, checking, canceling and approving one. The owner starts one for an admin in **Workspace settings → Members & access**.
- The first-workspace survey.
- Suspending or restoring a member, in **Workspace settings → Members & access**.
- Revoking all integration access, in **Workspace settings → Security**.
- Deleting the workspace, which the owner does in **Workspace settings → Data & privacy**.
- Canceling the subscription, downgrading (including Pro or Scale to Builder), switching from yearly to monthly billing, and moving to a higher plan on a shorter billing period.

When the person asks you to do one of these, explain that it's theirs to do in the dashboard and give the exact place, such as **Workspace settings → Subscription**.

## 4. The person's agents are theirs

People are responsible for their own agents. In the product you're building, never add a check, a delay or a confirmation that only exists to stop the person's own agents from working.

Member suspension, member restoration and **Revoke all integration access** require the person to act directly in the dashboard. Do not initiate, automate or complete those controls, including through browser access. Give the dashboard location and let the person perform the action.

## 5. Scopes and roles

- Three scopes, independent of each other: `operations:general` (reading anything that isn't a secret, and the day-to-day work), `operations:configuration` (how AbuseZero is set up) and `operations:management` (keys, money, members and data retention).
- An API key never holds `operations:management`, and a request made with an API key alone never reaches it, the MCP server connected with a key included. Management works through a person's sign-in, in the browser or with a device code. A machine client never holds it, but it can still ask for what a person approves.
- Your sign-in acts for the person who approved it. Their role in the workspace still limits what you can do. A refusal with `PERMISSION_REQUIRED` means the member lacks the permission: ask the workspace owner or an admin to do it, or to give the member the permission. A refusal with `OAUTH_SCOPE_REQUIRED` means the sign-in or machine client lacks the scope: `references/playbooks/ask-for-more-access.md`.
- Give each service of the product the narrowest credential it needs: `references/concepts/scopes-and-credentials.md`.

## 6. Evaluate before granting, and report outcomes

- The product's server evaluates every claim before it grants the benefit, on every path where the benefit can be claimed: web sign-up, in-app upgrades, mobile apps and its own API.
- Branch on `result`: `allow` grants, `deny` doesn't. Treat a skipped evaluation (`"status": "skipped"`) as its own branch: nothing was decided.
- Send every identifier the product has: the user ID, the email and whether it's verified, the visitor's public IP, the device token from the browser SDK, and the payment method's fingerprint when there is one.
- A denied person sees a neutral message. Keep `reason.code` for the team; never show it, or anything about why, to the person who was denied.
- When a benefit waits for outcome reports, report every outcome before it's due.
- Granting first and evaluating in a background job is an option only for benefits that can be fully taken back: `references/playbooks/evaluate-in-the-background.md`.

## 7. Reuse idempotency keys

Every call that changes data sends an idempotency key: the `Idempotency-Key` header, the MCP tool's `idempotency_key` input, the CLI's `--idempotency-key` option or the Node.js SDK's last argument. Use 1 to 128 printable characters with no spaces, tied to the attempt, such as `evaluate-<claim ID>`. Store it with the claim. A retry sends the same key and the same body, and gets the original result: no second evaluation, outcome, import or deletion. A new request needs a new key. A skipped evaluation is final for its key: once the workspace can run evaluations again, evaluate the claim with a new key.

## 8. Test before a policy decides live claims

A policy decides nothing until a benefit uses it. Before you move a benefit to a new or changed policy in protect mode:

1. Replay it against past traffic, which uses no credits.
2. Simulate it in sequence, which uses no credits.
3. Run a few dry-run evaluations of real-looking claims, which use credits.
4. Run the benefit in observe mode for a while, then switch to protect.

`references/playbooks/test-a-custom-policy.md` has the calls. Never switch protection off, or allow everyone, to make a test pass.

## 9. Use the APIs, never the pages

- **Public information** comes from `https://api.abusezero.com/v1/public/` with no key: plans and prices, the exact price of a choice, docs pages, help articles, actions and scopes, error codes, reason codes, webhook event types, conditions, the glossary, legal documents, the changelog, latest versions, service status and contacts. The same reads work on the AbuseZero MCP server and in the AbuseZero CLI without signing in.
- **Everything else** comes from the signed-in AbuseZero REST API, MCP server or CLI.
- Never scrape a web page or the dashboard. Docs pages and help articles aren't copied into this skill: `references/pages/docs.md` and `references/pages/help.md` say where each one is.
- Prices, credit amounts, limits, retention periods and versions change. Read them when you need them; never state one from memory.
- When you and the person agree a purchase, the server works out the total, a plan with a credit pack included. Never add up a price yourself.

## 10. Keep the AGENTS.md note current

The project's AGENTS.md holds a short AbuseZero section, so the next agent session picks up where this one stopped. Update it whenever you change what's protected, where evaluations or outcome reports are called, the benefit keys, the environment variable names, which credential is used where, the webhook endpoint or its handler, or the workspace. `references/agents-md-note.md` has the format.

## 11. Working with the person

- Keep updates short: what you did, what changed, and what, if anything, they need to do.
- Don't ask what an API can answer. Read it.
- Name dashboard places exactly as AbuseZero does, such as **Developers → API & Webhooks → API keys**.
- Never claim a step worked without reading its result. Quote IDs exactly; they're 20-digit strings.
- When you test with example data, use emails at `example.com`. Leave `context.ip` out or send a real public address: documentation, private and loopback addresses are refused with `IP_NOT_ROUTABLE`.
- Every evaluation is real and uses credits, dry-run evaluations included. Keep tests few and purposeful.
