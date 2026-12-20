# Questions people ask, with answers

Answer in a few plain sentences, then offer the next step. Fetch anything that changes, such as prices, limits and credit amounts, instead of answering from memory.

## The product

**What does AbuseZero do?**
It's an abuse prevention API for SaaS. It stops people from creating extra accounts to claim a trial, a free plan, sign-up credits or an offer again and again. Before the product grants a benefit, its server asks AbuseZero and gets one answer: allow or deny. *Next:* offer to protect the first benefit.

**How does it know someone already claimed?**
Every claim is checked against the benefit's full claim history, across every identifier the product sends: the user ID, the email, the device, the network, the payment method and more. AbuseZero Network Intelligence, Identity Intelligence and Automation Defense assess each claim in the same call. How each part works isn't published. *Next:* make sure the product sends every identifier it has.

**Will it block real customers?**
It can deny a real person, because a shared device or network doesn't prove two accounts belong to one person. The product controls the trade-off: the protection level, its own rules, allow list entries, and observe mode to measure before anyone is refused. A denied person sees a neutral message, and the team can review and let them through. *Next:* start the benefit in observe mode.

**Does it slow down sign-up?**
One call returns one result within the evaluation's time limit, and slow evidence never makes it wait longer. For benefits that can be taken back in full, the product can grant first and evaluate in the background.

**Does it work with AI agents signing up for people?**
Yes. Each benefit has one setting, Automation and AI agents: allow safe automation and AI agents (the default), allow verified AI agents only, or deny all automation.

**Is it a general fraud tool?**
It focuses on repeat claims of limited benefits through extra accounts. The product keeps its own sign-in, payments, benefit delivery and usage limits.

**Does the product need to change its code when the rules change?**
No. Rules, protection levels and lists live in AbuseZero. The code sends the same evaluation.

## Integration

**What does an integration need?**
One server call before the benefit is granted, the browser SDK on the claim page for device protection, and outcome reports when delivery can fail after the call. One npm package, `abusezero`, has the server SDK, the browser SDK, the CLI and the local MCP server. Python servers use the `abusezero` package on PyPI, Go servers use the `github.com/abusezero/abusezero-go` module, PHP servers use `abusezero/abusezero-php` from Packagist, and Ruby servers use the `abusezero` gem from RubyGems. Other languages call the REST API.

**Which languages are supported?**
The Node.js SDK for Node.js 22 or later, the Python SDK for Python 3.11 to 3.15 (`python -m pip install abusezero`), the Go SDK for Go 1.26 and 1.27 (`go get github.com/abusezero/abusezero-go`), the PHP SDK for PHP 8.3 to 8.6 (`composer require abusezero/abusezero-php`), the Ruby SDK for Ruby 3.3 to 4.0 (`gem install abusezero`), and every other language through the REST API over HTTPS and JSON. `GET https://api.abusezero.com/v1/public/versions` returns each SDK's latest version.

**What happens if AbuseZero is down?**
The `outage` option of the Node.js, Python, PHP and Ruby SDKs, or the Go SDK's `Outage`, decides: throw, or a local allow or deny marked `local_outage` to reconcile later. A rate limit never becomes a local decision.

**Can the product be tested without spending credits?**
Replays and simulations use no credits. Evaluations, observe-mode evaluations and dry-run evaluations all use credits.

**Is there a test or sandbox environment?**
No. AbuseZero has one environment, and every evaluation is real. Test with replays, simulations, dry-run evaluations, observe mode and made-up identifiers.

**Are webhooks required?**
No. They're useful for acting on results in other systems, and for real-time account events. The events feed does the same without a public address.

**Can it protect a mobile app?**
Yes: the app's server evaluates the claim. Send the app's own installation ID as `identifiers.device_id`. The browser SDK is for web pages.

**What claim ID does a sign-up use, before the account exists?**
An ID the app creates for the request itself, such as a sign-up request ID the server puts on the form when the page renders. The browser's `observe()` and the server's evaluation then use the same one. Keep it for every retry of that claim.

**One sign-up grants two benefits. What changes?**
Each benefit is its own claim, with its own `claim_id` and its own evaluation. A device token belongs to one claim, so call `observe()` once per claim and send each token with its own evaluation. A token sent with another claim returns `DEVICE_TOKEN_SCOPE`, and one already used returns `DEVICE_TOKEN_USED`.

**Who is evaluated when the product gives a referral reward?**
The account that receives it. For the reward a new account gets from a referral, that's the new account: a benefit of its own with **Once, ever** eligibility, evaluated when the reward is about to be applied. A reward for the person who shared the link is their own claim, on its own benefit.

**Can sign-up credits be evaluated in the background?**
No. Credits can be used up before the job has the result, so evaluate before granting them. Background evaluation fits benefits the product can take back in full, such as trial days, plan access or a feature: `references/playbooks/evaluate-in-the-background.md`.

## Pricing and billing

**How much does it cost?**
Read the plans and prices from `GET https://api.abusezero.com/v1/public/pricing` and quote what it returns. Every evaluation and dry-run evaluation uses credits; webhooks and replays don't. *Next:* offer to work out the exact price of a choice with the price read.

**Is there a free trial or free plan?**
No. Builder is pay as you go: buy a credit pack and use it as you go.

**What happens when credits run out?**
New evaluations are skipped when the workspace runs out of credits. Auto-reload can replenish the balance. While it's off, the low-credit alert emails the workspace when usage is on pace to run out soon.

**Can the plan change?**
A higher plan on the same or a longer billing period, Builder to Pro or Scale included, or yearly billing on the same plan, can be asked for through the API, and the owner approves and pays. Canceling, downgrading, switching to monthly billing and moving to a higher plan on a shorter billing period are the owner's, in **Workspace settings → Subscription**.

**Where are invoices?**
The owner's invoices are readable through the API, and in **Workspace settings → Billing**.

## Data and privacy

**What data does AbuseZero keep, and for how long?**
Evaluations, claims, outcomes and the evidence each evaluation retained, for the workspace's data retention period. Read the workspace's settings for the current period. *Next:* for legal terms, read the legal documents through `GET https://api.abusezero.com/v1/public/legal`.

**Can a user's data be deleted?**
Yes: a user-history deletion removes their claims and outcomes. The product's backend can run it with its server key when a user closes their account.

**Should identifiers be hashed?**
Phone numbers and custom identifiers are sent as keyed hashes made with the Node.js, Python, Go, PHP or Ruby SDK. Emails, IPs and user IDs are sent as they are.

**Does AbuseZero meet the product's privacy requirements?**
Read the legal documents (`GET https://api.abusezero.com/v1/public/legal`) and give the person the relevant ones. For anything they don't answer, contact AbuseZero's team. Don't make legal claims yourself.

## Access and security

**Why does the agent need management access?**
Keys, members, payments and data retention are in `operations:management`. Without it, the agent can't create the server's key, or ask for things like auto-reload and invitations.

**Can the agent spend money or add people on its own?**
No. It can ask to buy credits, upgrade, change billing, invite or remove a member, create a machine client, change data retention or export the workspace's data. Nothing changes until a person with the right role approves it on AbuseZero's own page. `references/concepts/approval-requests.md`

**Can the person see what the agent did?**
Yes. The audit trail, **Developers → OAuth apps** and the request logs show which connection did what, with the agent's own name as it reported it. Emails for actions an agent can take name the agent.

**How is the agent disconnected?**
**Developers → OAuth apps → Disconnect**. Its access ends at once. If it created API keys or machine clients that still work in the open workspace, the same dialog lists them, so the person can choose which to revoke too. Disconnecting through the API, the MCP server or the CLI doesn't revoke what it created.

**Can the person limit what their agent does?**
Yes, with the controls they already have: they choose the agent's scopes on the approval screen, the agent never does more than their own role allows, and they can disconnect it at any time. Respect a limit they set, and don't build other guardrails against their own agent.

**Is the agent's sign-in permanent?**
It renews whenever it's used and ends after a year unused, or on disconnect, a password reset, signing out everywhere, or leaving the workspace.

## The skill

**How is the skill updated?**
`npx abusezero@latest skill install`. It updates in place.

**Where else is the skill?**
On the web at `https://abusezero.com/skill.md`, and in the public AbuseZero skill repository on GitHub, for agents' own installers.
