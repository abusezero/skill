# Example situations

Worked examples of whole tasks, start to finish. Each names the files with the details.

## 1. "Add AbuseZero to the app" (no account yet)

The person runs an AI writing tool with 50 free credits at sign-up and has no AbuseZero account.

1. Ask whether they have an account: no.
2. Read plans and prices from the public API. Agree Builder with a credit pack, and the workspace name "Inkwell". Read the pack's exact price from the price read and tell them.
3. `npx abusezero@latest setup`; give the link in chat. They review, sign in and pay.
4. Create the benefit `signup_credits` (once, `assume_granted`, Balanced, observe), a restricted key with `operations:general` into `.env.local` as `ABUSEZERO_SECRET_KEY`, and add the AbuseZero section to AGENTS.md.
5. Evaluate in the sign-up handler before granting credits; add `observe()` to the sign-up form; add the site to the site list.
6. Dry-run evaluation, then one real sign-up in a test account; read the evaluation and the integration status.
7. Tell the person: credits are evaluated in observe mode; after a week of results you'll propose switching to protect.

Files: `playbooks/onboard-a-new-customer.md`, `playbooks/protect-the-first-benefit.md`.

## 2. "Connect to the AbuseZero account and protect the new referral program"

1. `npx abusezero@latest login`; the person approves the workspace "Acme".
2. Read the AGENTS.md note and the current benefits.
3. Create `referral_bonus` (rolling, 30 days, `report_outcome`, because the bonus is paid only after the referred user's first payment).
4. Evaluate when the referral is created; report `granted` when the bonus is paid, `not_granted` when the referred user never pays.
5. Update the note.

## 3. "Why was jordan@example.com denied?"

1. `GET /v1/evaluations` with `query` set to the email; open the latest.
2. Reason `prior_claim_device`; the association graph shows two earlier trials from the same device.
3. Report to the person: the device is linked to two earlier trials; that can mean a shared computer. Offer: allow this user on the trial, or leave it.
4. They choose to allow: add an allow list entry for the user ID on `pro_trial`, with the reason, and record a grant after a deny if the product starts the trial now.

## 4. "Block this domain, it's all fake sign-ups"

Add a block list entry for the domain, for the benefits concerned, with a reason and an expiry of 30 days. Then read recent evaluations from that domain to confirm the denials. Mention that a block entry decides claims outright, whatever the policy says.

## 5. "Make the trial stricter"

1. Replay recent evaluations against `strict`: 31 results would change.
2. Open five of them with the person's criteria in mind; four look like repeat claims, one looks real.
3. Propose: move to Strict, plus an allow rule for verified emails with no earlier claims. Create it as a new policy, replay and simulate it: 27 would change.
4. Move the benefit to the new policy in observe mode for a few days; compare `observed_result`; then protect.

File: `playbooks/test-a-custom-policy.md`.

## 6. "Warn the team when credits run low"

While auto-reload is off, the low-credit alert emails the workspace when credits would run out soon at the current pace. Agree on auto-reload with the person, when it runs and the amount, then ask for it and give the owner the approval link. Subscribe the monitoring to the account events for credits low and out.

## 7. Evaluations suddenly return skipped

1. Skip reason `insufficient_credits`; account status confirms zero credits.
2. With a saved payment method: agree a credit pack with the owner, read its price, ask for it, and give them the link to pay. Read the payment until it's `succeeded`.
3. Evaluate the skipped claims again, each with a new idempotency key: a skip is final for its key.
4. Propose auto-reload, which the owner approves too.

## 8. "Upgrade Acme to Pro"

Get a quote for the change and tell the owner what it costs today and when it renews. Once they agree, ask for it. The payment comes back with `requires_action`: give the owner its `payment_page_url` in chat, with "This moves Acme to Pro, monthly. Open this link to review it and pay: …". They pay there, or decline, and their bank's confirmation happens on the same page. Read the payment until it's `succeeded`, then carry on. If it's `canceled`, ask before you try again.

## 9. "Rotate the keys, a contractor had access"

Roll the server's key with a 1-hour overlap; write the new secret into the env file and the host's settings; redeploy; confirm the new key is used; revoke the old key. Rotate the webhook signing secret, which also overlaps for 24 hours. Ask to rotate the CI machine client's secret, give the person the approval link, and deploy the new secret as soon as they approve it: the old one stops at once. Tell the person what was replaced; never show the values.

## 10. "Set up webhooks so the CRM knows about denials"

Write the handler, deploy it, add the endpoint for `evaluation.completed` with denied-only on, write the signing secret from that response into `ABUSEZERO_WEBHOOK_SECRET`, send a test event, check the delivery log, and update the note.

## 11. A user closes their account

Wire `requestDataDeletion()` into the product's account-closure flow, with a dry run in the first version to check counts, and a job that reads the deletion's status while it is pending. Stop polling when it is complete or blocked. If it is blocked, contact support for help.

## 12. "Import last year's trials"

Read the trials table in pages of 1,000; send each as an import batch with its own key, `benefit: "pro_trial"` and the workspace's time zone; wait for `ready_to_review`; list problems and tell the person; confirm after they agree; dry-run an imported user to show the history counts.

## 13. Three QA accounts keep being denied

Add allow list entries for the three emails on the benefits QA tests, with the reason "QA accounts" and an expiry at the end of the quarter.

## 14. "Is AbuseZero working?"

Run the one-minute check: integration status, account status, recent analytics, browser collection, overdue outcomes, failed requests. Report in three lines.

## 15. "Add Sam to the workspace"

Check the plan has a free team seat. With `operations:management`, ask to invite Sam with the role the person names, and give them the approval link. If Sam should be an admin, only the owner can approve it: say so. Once it's approved, AbuseZero emails Sam, who accepts the invitation themselves.

## 16. "Cancel the subscription"

That's the owner's, in **Workspace settings → Subscription**. Give them the place. Don't try it through the API.

## 17. A webhook endpoint was disabled

`disabled_reason` is `failures`; the delivery log shows `timeout`. The handler did the work before replying. Move the work to a queue, deploy, send a test event, enable the endpoint, resend the `not_sent` deliveries the person needs.

## 18. The browser data status is `site_not_listed`

The product moved to a new domain. Add it to the site list, deploy nothing else, submit a claim on the new domain, and confirm `browser_data` is `collected`.

## 19. A CI job needs to create benefits

Ask for a machine client with `operations:configuration` for CI, and give the person the approval link. Read the approved request once, and put the ID and secret from its `result` into CI's secret settings as `ABUSEZERO_CLIENT_ID` and `ABUSEZERO_CLIENT_SECRET`. The job runs `npx abusezero@latest login --machine-client`, then its commands.

## 20. The person asks the agent to approve or pay for them

The person says "just approve it yourself". Don't: approving, declining and paying are theirs. Say so in one line, give them the link again with what will happen and what it costs, and read the result once they've decided.

## 21. Someone else's link

The person forwards a link to approve an agent they didn't start, with an unfamiliar code. Tell them to decline it. Check **Developers → OAuth apps** for anything they don't recognize.

## 22. The person wants a second workspace for another product

Agree its plan and name, start the session for a new workspace on the onboarding approval screen; the person, already signed in, pays. Select the new workspace for that project, and keep each project's AGENTS.md note on its own workspace ID.
