# Support situations

Start with the [support guide](https://abusezero.com/support.md), also included as `references/support.md`, for the current public help and contact workflow. The situations below cover investigations using authorized workspace access.

What to do when the person, their team or their users report a problem. Investigate through the API first, fix what the product controls, and tell the person plainly what happened and what changed.

## "A new customer says they were denied the trial"

1. Find the evaluation: `GET /v1/evaluations` with the user's email or claim ID as `query`.
2. Read its `reason`, `inputs`, policy version and, for a prior-claim reason, its association graph.
3. Tell the person what the evaluation recorded, in plain words, and what you can't know: a shared device or network doesn't prove two accounts belong to one person.
4. If the person decides this user should get it: add an allow list entry for the user on that benefit, with a reason, and, if the product grants it now, record a grant after a deny on that evaluation.
5. Give the product's support team a neutral reply for the user, such as: "Thanks for reaching out. Your account has been reviewed, and you can start your trial now." Never tell the user the reason code, the risk score or which identifier matched.

## "Lots of real users are being denied"

Compare evaluations before and after the change in denials: their `policy.version`, `inputs` and reasons (`GET /v1/analytics/denial-reasons`). Common causes on the product's side: a new or stricter policy, a benefit moved to protect too early, the server's own IP sent as `context.ip`, or a test account's claims counting against real users. Fix the cause, then propose to the person a protection level or rule change, tested against past traffic first.

## "Sign-up got slower"

Read the request logs for the evaluation requests' status and errors. Every evaluation finishes within its time limit; a slow claim usually comes from retries in the product's code or from the product waiting on something else. For benefits that can be taken back in full, the product can grant first and evaluate in a background job: `references/playbooks/evaluate-in-the-background.md`.

## "An email says an app was connected, and nobody recognizes it"

Treat it as unauthorized until proven otherwise:

1. The person disconnects it in **Developers → OAuth apps** at once, or you do, with `operations:management`. In the dashboard, the same dialog lists the API keys and machine clients the app created in the open workspace that still work: the person selects them, so they're revoked too.
2. Read the audit trail for what that connection did (`GET /v1/audit-logs`): each entry's `connection` is the app's OAuth client ID and `reported_agent` is what the agent said about itself. In the dashboard, **View activity** next to the app opens the audit trail filtered to it.
3. Rotate every secret it could have read: `references/playbooks/rotate-keys.md`.
4. Tell the person what you found.

## The person received a link to set up AbuseZero or approve an agent that they didn't expect

Tell the person to decline it and not approve it. A real approval screen only appears because the person asked their own agent for it. For a device sign-in, the code on the screen also matches the one their agent shows.

## "An email says approval is needed"

A machine client in the workspace asked for something a person approves. The button in the email opens the approval request on AbuseZero, and the page says who asked and what will happen. If nobody expected it, tell the person to decline it, then find out which machine client asked and what uses it. Revoke it if nobody recognizes it: `references/concepts/approval-requests.md`.

## "An email says a key expires soon"

Roll or replace the key before it expires, deploy the new secret, and let the old one lapse: `references/playbooks/rotate-keys.md`.

## "An email says a payment failed"

`references/playbooks/low-credits-and-failed-payments.md`. Ask to pay it with a saved payment method, and give the owner the payment's link in chat: they pay there, and confirm with their bank on the same page if it asks.

## "Evaluations are being skipped"

Read the skip reason and the account status, then `references/playbooks/low-credits-and-failed-payments.md`. Skipped evaluations aren't in the evaluations list. List them with `npx abusezero@latest skipped-evaluations list` (`GET /v1/skipped-evaluations`, `abusezero_list_skipped_evaluations`): each shows its claim ID, benefit, reason and time, filtered by benefit, reason and days. The `evaluation.skipped` webhook event carries the same claim ID. Afterwards, evaluate the skipped claims again, each with a new idempotency key: a skip is final for its key.

## "The workspace is suspended"

Every request is refused. Only AbuseZero's team can help: `references/playbooks/contact-support.md`, with the `request_id` and the workspace ID. Don't retry, rotate or reconfigure anything.

## "Webhooks stopped arriving"

Read the endpoint's `status` and `disabled_reason`, then its recent deliveries and their errors. Fix the cause, send a test event, enable the endpoint, and resend the deliveries that weren't sent: `references/troubleshooting.md#webhooks`.

## "One of the product's users wants their data deleted"

Run the user-history deletion, dry run first: `references/playbooks/delete-a-users-history.md`. The product's own data is the product's to delete.

## "The QA accounts keep getting blocked"

Add allow list entries for the QA emails on the benefits they test, with a reason and an expiry when the arrangement ends. Don't loosen the policy for everyone.

## "The workspace is over the plan's limits"

Evaluations of some benefits can be skipped with `benefit_paused`. The owner chooses what stays active while over the limit, or upgrades. Team seats and protected benefits come from the plan. Read the plan's limits, explain the options in a few lines, and do what the owner chooses.

## The person wants to cancel or downgrade

That's the owner's, in **Workspace settings → Subscription**. Tell them where it is. Never argue them out of it.

## The person wants to delete their account, or change their email or password

The person's own sign-in and security are theirs, in the dashboard. Give them the place in one line.

## The person lost their two-factor device

They sign in with one of their backup codes. If those are gone too, they email support@abusezero.com from their account's email address and ask for account recovery. AbuseZero's team reviews each request. You can't do it for them.

## "Someone left the team"

Their sign-ins stop working for the workspace at once. Keys and machine clients keep working. Rotate the secrets they knew, and update the AGENTS.md note if an owner of a credential changed.

## "Is Saved real money?"

Saved is the value of the claims AbuseZero denied, from the value set on each benefit. It's the workspace's own figure. Some denied claims can come from real people, so it isn't a promise of recovered revenue. Read it with `GET /v1/analytics/value`.
