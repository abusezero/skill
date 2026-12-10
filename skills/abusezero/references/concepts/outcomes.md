# Outcomes

An outcome records what happened after an evaluation: whether the user actually received the benefit. Outcomes are the claim history that every later evaluation is checked against, so accurate outcomes make every later decision better. Reported outcomes, imported claim history and grants after a deny all join the same history.

## Two tracking models

Each benefit chooses one in `config.outcome_tracking`:

| Model | What happens | Fits |
|---|---|---|
| `assume_granted` (default) | Every allowed claim counts as delivered at once, as `assumed_granted`. Report only corrections. | The product grants as soon as AbuseZero allows. |
| `report_outcome` | An allowed claim starts as `awaiting_outcome` with a `due_at`. The product reports `granted` or `not_granted` before then. | Delivery can still fail after the evaluation, for example at a payment step. |

When a report is due and doesn't arrive, the outcome becomes `outcome_unknown`. The benefit's `config.missing_outcome_behavior` decides what that means: `hold_eligibility` (default) still counts the claim; `release_eligibility` doesn't, so the user can claim again.

## States

| State | Meaning | Counts as an earlier claim |
|---|---|---|
| `assumed_granted` | Allowed under `assume_granted`. | Yes |
| `awaiting_outcome` | Allowed under `report_outcome`, waiting for the report. | Yes |
| `granted` | The product reported that the user received it. | Yes |
| `not_granted` | The product reported that the user didn't receive it. | No |
| `reversed` | Delivered, then taken back. | Yes |
| `outcome_unknown` | The report window closed without a report. | Depends on `missing_outcome_behavior` |

## Reporting

`POST /v1/evaluations/{id}/outcome`, where `{id}` is the evaluation's ID:

```json
{ "outcome": "not_granted", "reason": "Card declined at checkout", "external_outcome_id": "order_20481" }
```

| Field | Meaning |
|---|---|
| `outcome` | `granted`, `not_granted` or `reversed`. |
| `reason` | 3 to 500 characters. Required for `not_granted` and `reversed`, and for a grant after a deny. |
| `external_outcome_id` | Optional: the product's own ID for the delivery, such as an order ID. |

Only valid changes are accepted:

| Report | Accepted from |
|---|---|
| `granted` | `awaiting_outcome`, `outcome_unknown`, `assumed_granted` |
| `granted` with a `reason`, on a denied evaluation | No outcome yet, or `not_granted` from an earlier evaluation of the claim |
| `not_granted` | `awaiting_outcome`, `outcome_unknown`, `assumed_granted` |
| `reversed` | `granted`, `assumed_granted` |

Reporting the state an outcome already has is safe and changes nothing. A conflicting report is refused with `OUTCOME_CONFLICT`; read the evaluation and its outcome, then report the correct state. Every report sends an idempotency key.

## Grants after a deny

Sometimes the product delivers a benefit AbuseZero denied: the team approves the claim, or a background evaluation is denied after the user has used part of the benefit. Report `granted` with a `reason` on the claim's latest evaluation. The claim then gets a `granted` outcome with `source: "override"`, counts toward eligibility like any grant, and its benefit value moves from Saved to Delivered. The evaluation still reads `deny`. Evaluating the same claim again with a new idempotency key returns `allow` with `previously_authorized`.

A grant after a deny records one claim. To let a person through on later claims too, add an allow list entry: `references/concepts/allow-and-block-lists.md`.

## Claim IDs and eligibility

- **Already allowed:** evaluating the same claim again returns `allow` with `previously_authorized`, and doesn't count a second claim.
- **Reported `not_granted`:** the claim is evaluated afresh.
- **Report overdue under `report_outcome`:** evaluating the claim again returns `OUTCOME_CONFLICT`. Report its outcome first.

## Calls

| Task | REST | CLI | MCP tool | Scope |
|---|---|---|---|---|
| Report an outcome | `POST /v1/evaluations/{id}/outcome` | `abusezero outcomes report <id>` | `abusezero_report_outcome` | `operations:general` |
| List outcomes | `GET /v1/outcomes` | `abusezero outcomes list` | `abusezero_list_outcomes` | `operations:general` |
| Read an outcome | `GET /v1/outcomes/{id}` | `abusezero outcomes get <id>` | `abusezero_get_outcome` | `operations:general` |

Over a person's sign-in, reporting needs the member permission to manage integrations, lists and imports. Every change of state is also sent to webhook endpoints as `outcome.updated`.

Read more: https://docs.abusezero.com/docs/concepts/outcomes and https://docs.abusezero.com/docs/guides/report-outcomes
