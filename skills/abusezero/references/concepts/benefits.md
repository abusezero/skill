# Benefits

A benefit is anything the product gives a user up front or within a limit: a free or discounted trial, a free plan, sign-up credits, a referral bonus or a promotional offer. Each benefit is a named configuration in AbuseZero, and every evaluation runs against exactly one of them.

Each benefit keeps its own claim history, eligibility window, protection and Automation and AI agents setting. A user who already took the trial may still be welcome to claim referral credits, so one benefit's history never blocks another.

## What AbuseZero handles for every benefit

- Every claim is checked against the benefit's full claim history, across every identifier the product sends.
- The eligibility window is applied to its exact boundary.
- Claims that arrive at the same moment and share identifiers are settled one at a time, so two parallel sign-ups can't both pass as someone's first claim.
- Every benefit carries a `revision`. An update made against an older revision is refused with `BENEFIT_CONFLICT`, so one change never silently overwrites another.
- Policy changes apply to future evaluations only, and each evaluation records the exact policy version it ran under.

## Settings

| Setting | Field | Values |
|---|---|---|
| Name | `name` | Up to 80 characters, shown in the dashboard. |
| Key | `key` | Lowercase letters, digits and underscores, starting with a letter, up to 64 characters. The product sends it as `benefit` in every evaluation. Set at creation; it never changes. |
| Protection | `policy_key` | `lenient`, `balanced`, `strict`, or the key of a custom policy. |
| Mode | `protection_mode` | `protect` or `observe`. |
| Eligibility | `config.eligibility` | How often one user can receive the benefit. Set at creation. To change it, create a new benefit. |
| Delivery confirmation | `config.outcome_tracking` | `assume_granted` or `report_outcome`. |
| If delivery isn't confirmed | `config.missing_outcome_behavior` | `hold_eligibility` or `release_eligibility`. |
| Automation and AI agents | `config.automation` | `allow_safe_automation` (default), `allow_verified_agents` or `deny_all_automation`. |
| Value | `config.value` | One `amount` in one `currency`: what one claim is worth. Reporting only; it never changes an evaluation. |

### Eligibility

```json
{ "kind": "once" }
```

```json
{ "kind": "calendar", "period": "month", "timezone": "Europe/Berlin" }
```

```json
{ "kind": "rolling", "days": 30 }
```

`period` is `day`, `week` or `month`; `timezone` is an IANA time zone name; `days` is a whole number from 1 to 365. Choose with the person: "once ever" fits a trial, "once per month" fits monthly promotional credits.

### Protect and observe

- **Protect** returns the policy's result.
- **Observe** always returns `allow` and records what the policy would have decided as `observed_result`. Start a new benefit in observe mode to measure how much repeat claiming it attracts, then switch to protect. The integration code doesn't change.

### Outcome tracking

- `assume_granted`: every allowed claim counts as delivered at once. Report only corrections. Fits products that grant as soon as AbuseZero allows.
- `report_outcome`: an allowed claim waits for the product's report, before its `due_at`. Fits products where delivery can still fail after the evaluation, for example at a payment step. `references/concepts/outcomes.md`.

## Choosing benefits with the person

Ask what the product gives away, then create one benefit per thing:

| The product gives | Benefit key | Eligibility | Outcome tracking |
|---|---|---|---|
| A 14-day Pro trial | `pro_trial` | once | `report_outcome` when a card step follows, otherwise `assume_granted` |
| 500 free credits at sign-up | `signup_credits` | once | `assume_granted` |
| A referral bonus for each invite | `referral_bonus` | rolling or once, as the program says | `assume_granted` |
| A monthly free generation allowance on a free plan | `free_plan` | once | `assume_granted` |
| A launch discount code | `launch_discount` | once | `report_outcome` when the discount applies at checkout |

The plan limits how many benefits a workspace protects. Read the plan's limits before you create several: `references/concepts/billing-and-credits.md`.

## Calls

| Task | REST | CLI | MCP tool | Scope |
|---|---|---|---|---|
| List benefits | `GET /v1/benefits` | `abusezero benefits list` | `abusezero_list_benefits` | `operations:general` |
| Create a benefit | `POST /v1/benefits` | `abusezero benefits create` | `abusezero_create_benefit` | `operations:configuration` |
| Update a benefit | `PATCH /v1/benefits/{id}` | `abusezero benefits update` | `abusezero_update_benefit` | `operations:configuration` |
| Delete a benefit (permanent) | `DELETE /v1/benefits/{id}` | `abusezero benefits delete` | `abusezero_delete_benefit` | `operations:configuration` |

An update sends `name`, `policy_key`, `protection_mode` and the current `revision`: read the benefit first. In `config`, send only the fields to change, or leave it out; the rest keep their saved values, and `value` is replaced whole. Fields: https://docs.abusezero.com/docs/api-reference/benefits.

Read more: https://docs.abusezero.com/docs/concepts/benefits
