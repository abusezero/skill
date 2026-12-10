# Reason codes

Every reason code an evaluation returns, 17 in all. A successful evaluation's `result` is always `allow` or `deny`; `reason.code` explains it, for reports, support tools and messages to the team. Branch your application on `result`, not on the reason, and handle a code you don't recognize like any other reason. The live list is `GET https://api.abusezero.com/v1/public/reasons`, which needs no key.

Never show a reason to the person who was denied. Show them a neutral message, and keep the reason for the team. See `references/playbooks/evaluate-and-report-outcomes.md`.

## Benefit history

| Code | Message | What it means |
|---|---|---|
| `prior_claim_user` | This user already received this benefit. | The same user, by your user ID (`subject.external_id`), already has a claim that counts toward eligibility. |
| `prior_claim_email` | An earlier claim used this email address. | An earlier claim used this email address. |
| `prior_claim_payment` | An earlier claim used this payment method. | An earlier claim used the same payment method. |
| `prior_claim_phone` | An earlier claim used this verified phone number. | An earlier claim used the same verified phone number. See [Hash and send a phone number](https://docs.abusezero.com/docs/guides/send-identifiers#hash-and-send-a-phone-number-step). |
| `prior_claim_device` | This device is linked to earlier claims. | The device behind this claim is linked to earlier claims, through [browser protection](https://docs.abusezero.com/docs/concepts/browser-protection) or the device ID you send. |

**Recommended action:** [open the evaluation](https://docs.abusezero.com/docs/api-reference/evaluations#retrieve-an-evaluation) to see the policy version it ran under and the inputs it received, and its [association graph](https://docs.abusezero.com/docs/concepts/association-graph) ([`GET /v1/evaluations/{id}/graph`](https://docs.abusezero.com/docs/api-reference/evaluations#retrieve-an-evaluations-association-graph)) to see the earlier outcomes behind the denial. If this person should receive the benefit, add an [allow list](https://docs.abusezero.com/docs/concepts/allow-and-block-lists) entry. If the earlier claim was never actually granted, [report its outcome](https://docs.abusezero.com/docs/guides/report-outcomes#report-a-benefit-you-didnt-grant-step) as `not_granted` so it stops counting.

## Network Intelligence, Identity Intelligence and Automation Defense

| Code | Message | What it means |
|---|---|---|
| `network_risk` | AbuseZero Network Intelligence flagged this connection. | The connection behind this claim was assessed as high risk. It shows in the `network` [signal family](https://docs.abusezero.com/docs/concepts/risk-score-and-signals#signal-families). |
| `identity_risk` | AbuseZero Identity Intelligence flagged this email address. | The email address behind this claim was assessed as high risk. It shows in the `identity` signal family. |
| `repeated_attempts` | AbuseZero detected repeated claim attempts. | This claim is part of a pattern of repeated attempts. |
| `automation` | AbuseZero Automation Defense denied this claim. | The claim came from automation that the benefit's setting doesn't allow. See [Bots and AI agents](https://docs.abusezero.com/docs/concepts/bots-and-ai-agents). |
| `protection_level` | AbuseZero managed protection matched this claim. | Your protection level decided the result. |
| `risk_threshold` | The AbuseZero Risk Score reached this policy's threshold. | The claim's overall risk reached the threshold set for this policy. |

**Recommended action:** check the evaluation's [signal families](https://docs.abusezero.com/docs/api-reference/evaluations#signals), in its evidence or the dashboard, to see which area was elevated. If your audience legitimately looks like this, for example a company that routes all traffic through one network, choose a [protection level](https://docs.abusezero.com/docs/concepts/protection-levels) that fits it, add an [allow list](https://docs.abusezero.com/docs/concepts/allow-and-block-lists) entry, or adjust your [custom policies](https://docs.abusezero.com/docs/concepts/policies-and-rules). For `automation`, review the benefit's **Automation and AI agents** setting on **Benefits → Edit benefit**. [Test against past traffic](https://docs.abusezero.com/docs/guides/test-changes-safely#test-against-past-traffic-step) before you change a live policy.

## Your lists and rules

| Code | Message | What it means |
|---|---|---|
| `allow_list` | An allow list entry matched this claim. | One of your [allow list](https://docs.abusezero.com/docs/concepts/allow-and-block-lists) entries matched, so the claim was allowed. |
| `block_list` | A block list entry matched this claim. | One of your block list entries matched, so the claim was denied. |
| `custom_policy` | Your rule “…” matched this claim. | A rule in one of your [custom policies](https://docs.abusezero.com/docs/concepts/policies-and-rules) decided the result. `rule` carries its ID. |

For `custom_policy`, the evaluation's details name the rule in the message. Responses from [`POST /v1/evaluations`](https://docs.abusezero.com/docs/api-reference/evaluations#create-an-evaluation) and [dry-run evaluations](https://docs.abusezero.com/docs/api-reference/dry-run-evaluations-simulations-replays#run-a-dry-run-evaluation) carry the message "One of your rules matched this claim." with the same `rule` ID.

**Recommended action:** these results are exactly what you configured. Review the matching entry or rule under **Policies** in the dashboard, or through the [Allow and block lists](https://docs.abusezero.com/docs/api-reference/access-lists) and [Policies](https://docs.abusezero.com/docs/api-reference/policies) endpoints.

## Policy defaults

| Code | Message | What it means |
|---|---|---|
| `default_allow` | No rule matched, so the policy's default allowed this claim. | Nothing in the policy matched, and the policy allows by default (`default_result`, see [Custom policy definition](https://docs.abusezero.com/docs/api-reference/policies#custom-policy-definition)). |
| `default_deny` | No rule matched, so the policy's default denied this claim. | Nothing in the policy matched, and the policy denies by default. |

## Repeat requests

| Code | Message | What it means |
|---|---|---|
| `previously_authorized` | This claim was already approved. | This claim ID already has its award for this user: it was allowed, or you recorded a [grant after a deny](https://docs.abusezero.com/docs/api-reference/outcomes#grant-after-a-deny) for it. `allow` is returned with the ID of that evaluation, instead of a new decision. See [Re-evaluating a `claim_id`](https://docs.abusezero.com/docs/api-reference/evaluations#re-evaluating-a-claim_id). |

**Recommended action:** nothing, if you're retrying the same award. To evaluate a new award, use a new claim ID.
