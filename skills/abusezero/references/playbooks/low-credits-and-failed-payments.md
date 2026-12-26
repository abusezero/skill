# Low credits and failed payments

When credits run out or a payment fails, evaluations are skipped: nothing is decided, and the product falls back to its skip branch. Fix it quickly. The owner approves every payment and billing change, so agree it first and have the link ready. Read `references/concepts/billing-and-credits.md` and `references/concepts/approval-requests.md` first.

## 1. Find out what's wrong

Read the account status: credits, plan, limits, auto-reload and whether the workspace is suspended. Then match the skip reason. Skipped evaluations aren't in the evaluations list. List them with `npx abusezero@latest skipped-evaluations list` (`GET /v1/skipped-evaluations`, `abusezero_list_skipped_evaluations`): each shows its claim ID, benefit, reason and time, filtered by benefit, reason and days. The `evaluation.skipped` webhook event carries the same claim ID.

| Skip reason | What it means | What you do |
|---|---|---|
| `insufficient_credits` | The workspace is out of credits. | Ask to buy credits or turn on auto-reload (step 2), or to upgrade (step 3). |
| `billing_overdue` | A payment is overdue. | Ask to pay the overdue invoice (step 4). |
| `benefit_paused` | The workspace is over its plan's limits. | Reduce usage, choose what stays active over the limit, or upgrade (step 3). |
| `service_inactive` | The workspace can't run evaluations right now. | Contact AbuseZero's team with the workspace ID: `references/playbooks/contact-support.md`. |
| `usage_limit_reached` | The workspace has reached its usage limit. | Contact support@abusezero.com to raise it, with the workspace ID: `references/playbooks/contact-support.md`. |

## 2. Buy credits or set up auto-reload

With a saved payment method, while you act for the owner:

- **Buy credits.** Agree the amount with the person and read its price from the price read. Then ask for it and give the owner the payment's `payment_page_url`, where they review it and pay. The credits are added once the payment is `succeeded`. In `INR`, it charges a card when UPI AutoPay is the default, so a workspace that pays only by UPI needs a card first: you get `PAYMENT_METHOD_REQUIRED`, and the billing approval link below adds one.
- **Auto-reload.** Agree when it runs (`usage_percent`) and the amount with the person. Then ask for it and give the owner the `approval_url`. Once they approve it, it charges the default payment method on its own. In `INR`, it charges a card, so a workspace that pays only by UPI needs a card first: you get `PAYMENT_METHOD_REQUIRED`, and the billing approval link below adds one.
- **The low-credit alert** emails the workspace on its own before credits run out at the current pace, while auto-reload is off. There's nothing to set.

Without a saved payment method, ask the owner to add a card in Workspace settings → Billing. When the owner signed you in, you can make a billing approval link with `"kind": "add_payment_method"` (`abusezero_create_billing_approval_link`) instead and give it to them (one of the eight moments). Read the link's status, and carry on once it's `completed`.

## 3. Upgrade

A higher plan on the same or a longer billing period, Builder to Pro or Scale included, or yearly billing on the same plan, with a saved payment method: get a quote for the change and tell the person what it costs. Once they agree, ask for it with the quote and give the owner the `payment_page_url`, where they review it and pay. Without a saved payment method, prepare the upgrade and give the owner the approval screen's link, where they add a payment method and pay. Canceling, downgrading, switching to monthly billing and moving to a higher plan on a shorter billing period are the owner's, in the dashboard.

## 4. Pay an overdue invoice

With a saved payment method, ask to pay it and give the owner the `payment_page_url`. It's charged to the default payment method unless you name a backup payment method, so when the default just failed, agree with the person which backup payment method to use, or first add a new payment method with the billing approval link in step 2. If the payment method is declined or the bank wants to confirm the charge, the owner sorts it out on the same page. Carry on once the payment is `succeeded`. Failed, overdue and authorization-required payments also email the owner a direct link to that invoice's page.

## 5. A suspended workspace

`WORKSPACE_SUSPENDED` refuses every request, reads included, whatever the credential. Retrying doesn't help, and keys and tokens stay valid, so there's nothing to rotate. Only AbuseZero's team can help: contact support with the `request_id`. Members can still sign in to the dashboard to view and export data.

## 6. After the fix

Skipped claims weren't decided. A skip is final for its idempotency key, so evaluate each claim again with a new key, or as the product's skip branch planned. Read the account status again, and tell the person what you did and what it cost.

## Prevent it next time

- Ask for auto-reload.
- Subscribe the monitoring to account events for credits low, credits out and payment failed: the events feed or webhooks (`references/concepts/monitoring.md`).
- Alert the owner on `evaluation.skipped`.

Read more: https://docs.abusezero.com/docs/troubleshooting#evaluations-return-status-skipped
