# Billing and credits

Billing is counted in credits. Whether an evaluation runs depends only on the workspace's available credits. Each workspace is its own billing customer, with its own plan, credits, payment methods and invoices.

Prices, credit amounts, what each plan includes and every limit live in AbuseZero and change. Never state one from memory: read the public plan and price reads, or the workspace's own billing reads. Every amount is in the currency's smallest unit, such as cents, and every read with an amount names its `currency`.

## What uses credits

- **Uses credits:** every evaluation, including evaluations on benefits in observe mode, and every dry-run evaluation, including evaluations in the Playground.
- **Uses none:** replays ("Test against past traffic") and simulations, which reuse retained evaluations; webhook deliveries, including test events, which are included on every plan; and a retry with the same idempotency key and body, which returns the original response.
- **Out of credits:** evaluations are skipped (`insufficient_credits`), never failed or silently allowed or denied.

## Plans

| Plan | How it works |
|---|---|
| Builder | Pay as you go: the workspace buys credit packs. |
| Pro and Scale | A monthly or yearly subscription with an allowance of credits. Once a period's allowance is used, evaluations use credits the workspace buys, from the same credit packs as Builder. |
| Custom plans | Plans arranged with AbuseZero's team and attached to the workspace, sometimes through a custom plan code. The API calls them `enterprise_plans`, and the pricing page calls this Enterprise. |

Plans also set protected benefits, team seats, retention, rate, burst and concurrency. Read the current plans, prices and what each includes from the public API, and the exact price of a choice from its price read: the server works out the total.

A Pro or Scale plan with a credit pack on top is one quote too: send `plan`, `interval` and the pack's `amount` to `GET https://api.abusezero.com/v1/public/pricing/quote`. It adds them up, and its `breakdown` shows the plan and the pack apart. A pack bought with a plan gets no first-purchase bonus.

## Currencies

Each workspace pays in one currency: `USD`, `EUR`, `GBP`, `AED`, `AUD`, `CAD`, `SGD` or `INR`. Its first successful payment sets it, and every billing read with an amount names its `currency`. Prices are set for each currency, not converted, and plan credits are the same in every currency.

- **You never choose a currency for the person.** Agent setup takes none; the person's approval and payment screens suggest one, and they can change it there.
- **A request that sends `currency` must send the workspace's.** Another one returns `CURRENCY_MISMATCH`. Leave it out to use the workspace's.
- **Changing the currency** switches the plan and credit purchases at once and charges nothing; the next plan charge is in the new currency. Past invoices keep theirs, and an auto-reload that's on keeps the amount and currency it was saved in until it's saved again. Agree the change with the owner first.
- **UPI is offered only in `INR`.** The person pays by UPI on screen and approves it in their UPI app; you can't pay by UPI for them. A monthly plan paid by UPI renews with UPI AutoPay, which payment method reads return as type `upi`, with no card digits. In `INR`, a card pays a yearly plan (its first payment and renewals), auto-reload, credit purchases you ask for through the API, and plan changes over ₹15,000 (monthly to yearly, and Pro to Scale on yearly billing). Leaving `INR` needs a card in the workspace, and UPI AutoPay is removed when the currency changes.

Read more: https://docs.abusezero.com/docs/api-reference/billing#currencies

## What you can do, and what the person does

| Task | Who | Scope |
|---|---|---|
| Read the plan, period, renewal date, usage, credit history, daily usage, limits, custom plans and account status | You, with any credential holding `operations:general`, API keys included | `operations:general` |
| Read invoices, payment methods, billing details, the upcoming charge, a payment's progress, and get a quote for a plan change | You, when you act for the owner | `operations:general` |
| Choose what stays active over the limit | You, when you act for the owner | `operations:configuration` |
| Save billing details | You ask, when you act for the owner. The owner approves it. | `operations:configuration` |
| Buy credits, upgrade, switch monthly to yearly, pay an overdue invoice | You ask, when you act for the owner. The owner approves it and pays with a saved payment method. | `operations:management` |
| Undo a scheduled downgrade, resume a canceled subscription, set up or change auto-reload, change the workspace's currency, choose the default payment method, reorder backup payment methods, remove a payment method, redeem a custom plan code | You ask, when you act for the owner. The owner approves it. | `operations:management` |
| Upgrade with no saved payment method | The owner, on the billing approval screen you link (`"kind": "upgrade"`) | One of the eight moments |
| Add a card | The owner, on the billing approval screen you link (`"kind": "add_payment_method"`) | One of the eight moments |
| Confirm a charge when the bank asks | The owner, on the page at the payment's `payment_page_url` | One of the eight moments |
| Cancel, downgrade (including Pro or Scale to Builder), switch yearly to monthly, move to a higher plan on a shorter billing period | The owner, in the dashboard | Never through the API |

The owner's billing actions, such as payments, invoices and payment methods, work over a person's sign-in only when that person is the workspace owner. A machine client counts as the owner only if the owner created it in the dashboard, or asked for it through their own agent and approved it. One that someone else's agent or another machine client asked for doesn't, even after the owner approves it. A machine client never holds `operations:management`, but it can still ask for anything in the table the owner approves. Admins and other members can't manage billing.

Nothing you ask for changes or charges anything until the owner approves it on AbuseZero's own page: `references/concepts/approval-requests.md`. The owner can pick another payment method there when one is declined, and confirm the charge with their bank.

## Auto-reload and the low-credit alert

- **Auto-reload** buys credits automatically as the workspace uses them, charging the default payment method on its own. Its `usage_percent` says when it runs: each time `75`, `80` or `90` percent of the usable credits the workspace had right after credits were last added is used. In `INR` it charges a card: the default when it's a card, otherwise the first card among the backups, and with no card in the workspace turning it on returns `PAYMENT_METHOD_REQUIRED`. Agree when it runs and its amount with the person before you ask for it.
- **The low-credit alert** emails the workspace on its own when credits would run out soon at the current pace. There's nothing to set, and it isn't sent while auto-reload is on.
- **Backup payment methods.** Every saved payment method other than the default is a backup payment method, in an order the owner sets. When an automatic charge is declined, AbuseZero tries the backups in order. The default can't be removed.

## When payments fail

A failed renewal or purchase leaves an overdue invoice. Evaluations can be skipped with `billing_overdue` until it's paid. Ask to pay it with a saved payment method, and give the owner the link. A workspace can also be suspended (`WORKSPACE_SUSPENDED`): every request is refused, reads included, and only AbuseZero's team can help. `references/playbooks/low-credits-and-failed-payments.md`.

## Agent setup bonus

A workspace created through agent onboarding gets the agent setup bonus after its first successful purchase, once per workspace. `agent_setup_bonus_credits` in the price quote and in the onboarding session's start and status says how many credits it is for the plan and period. Quote that number, and only for a workspace you set up through agent onboarding; never promise credits the API didn't return. A workspace created with a custom plan code doesn't get it. Once granted, credit history lists it as `agent_setup_bonus`.

Read more: https://docs.abusezero.com/docs/developer-faq#credits
