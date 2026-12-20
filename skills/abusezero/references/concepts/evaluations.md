# Evaluations

An evaluation is one decision on one claim: should this user receive this benefit, right now? The product's server calls `POST /v1/evaluations` before it grants anything, and AbuseZero returns `allow` or `deny`.

Everything AbuseZero knows about the claim comes together in this one call: the user's identifiers, the benefit's full claim history, the policy, the device and network assessments, and AbuseZero Automation Defense. The product's code asks one question and acts on one answer. The decision logic lives in AbuseZero, where it can change without a code change.

## Guarantees to build on

- **One final result.** Every successful evaluation returns `allow` or `deny` within the evaluation's time limit. A technical problem is always an explicit error, never a disguised result.
- **Safe retries.** Every evaluation needs an idempotency key. A retry with the same key and body returns the original result instead of a second evaluation.
- **Stable claim IDs.** `claim_id` identifies one award in the product. Evaluating an already approved claim again returns `allow` with the reason `previously_authorized`, instead of counting a second claim. A new award needs a new claim ID.
- **On time, with what it has.** When a source of evidence is slow or unavailable, the evaluation finishes on time and reports exactly which inputs it received.
- **Saved before success.** The evaluation, the claim and its idempotency record are saved before a successful response returns.
- **Recorded policy version.** Each evaluation records the policy version it ran under, so any past decision can be explained after the rules change.

## What the product sends

| Field | Required | What it is |
|---|---|---|
| `benefit` | Yes | The benefit's key, such as `pro_trial`. Not its ID. |
| `claim_id` | Yes | The product's ID for this one award, such as the trial's ID. 1 to 128 printable characters, no spaces. |
| `subject.email` | Yes | The user's email address. |
| `subject.external_id` | No, recommended | The product's user ID. Without it, AbuseZero identifies the user by email. |
| `subject.email_verified` | No | `true` only when the product verified the email. |
| `context.ip` | No | The user's public IP address, never the server's or a load balancer's. |
| `context.user_agent`, `context.session_id` | No | The browser's user agent and the product's session ID. |
| `identifiers.device_token` | No | The value the browser SDK returned. Send it whenever there is one, whatever its status. |
| `identifiers.device_id` | No | The product's own device ID, such as a mobile installation ID. |
| `identifiers.browser_cookie_id` | No | The product's own first-party browser cookie ID. |
| `identifiers.payment` | No | The payment method as `provider`, `scope` and `fingerprint` from the product's payment processor. |
| `identifiers.phone_hash`, `identifiers.phone_verified` | No | A keyed hash of the phone number, made with the Node.js SDK's `createPhoneHash`, and whether the product verified it. Both or neither. |
| `identifiers.custom` | No | Up to 10 custom identifiers, registered first. |
| `request` | No | The incoming request the server received: its method, full URL and headers. With the Node.js SDK, pass it as `evaluate(input, idempotencyKey, { request })`. |

The more identifiers the product sends, the more history each evaluation connects. Send everything the product has. Guide: https://docs.abusezero.com/docs/guides/send-identifiers

## What comes back

```json
{
  "object": "evaluation",
  "id": "17730315809590142133",
  "result": "allow",
  "risk": { "score": 10, "band": "low" },
  "reason": { "code": "default_allow", "message": "No rule matched, so the policy's default allowed this claim." },
  "outcome": { "state": "assumed_granted", "due_at": null }
}
```

| Field | Meaning |
|---|---|
| `result` | `allow` or `deny`. The product acts on this field alone. |
| `risk` | The AbuseZero Risk Score (`score`, `null` when none was produced) and its `band`: `low`, `elevated`, `high` or `not_assessed`. |
| `reason` | A stable `code` and a readable `message`. Every code is in `references/tables/reasons.md`. |
| `outcome` | For an allowed claim, the outcome AbuseZero tracks and when it's due. `null` for a denied claim. |

### Skipped evaluations

When the workspace can't run an evaluation, the response has no `result`:

```json
{ "object": "evaluation", "status": "skipped", "reason": "insufficient_credits" }
```

No decision was made, and the SDK's `outage` option doesn't apply. A skip is final for its idempotency key: once the workspace can run evaluations again, evaluate the claim with a new key. The product handles a skip as its own branch, decided in advance with the person: for example, hold the grant and evaluate the claim again once the workspace can run evaluations, or grant it and have the team review it. Skip reasons and their fixes are in `references/tables/errors.md`. A skip for billing reasons is fixed in billing: `references/playbooks/low-credits-and-failed-payments.md`.

AbuseZero keeps each skip with its claim ID for the workspace's data retention period. `GET /v1/skipped-evaluations` lists them, so the product can evaluate those claims again, each with a new key.

### The full record

`GET /v1/evaluations/{id}` adds `benefit`, `claim_id`, `mode`, `policy` (`id` and `version`), `created_at`, `inputs` (each identifier `received` or `missing`), `browser_data` (what reached it from the browser SDK) and, in observe mode, `observed_result`.

- `GET /v1/evaluations/{id}/graph`: the association graph, the other claims this one connects to, earlier or later, with their outcomes.
- `GET /v1/evaluations/{id}/evidence`: the request exactly as received, with each signal family's assessment. Over a person's sign-in it needs the member permission to reveal personal identifiers.

## Signal families and the Risk Score

Each evaluation assesses four signal families: `identity`, `device`, `network` and `benefit_history`, each `clear`, `elevated`, `high` or `unavailable`. The AbuseZero Risk Score is a number from 0 to 100 in steps of 5. When an allow or block list, a rule or a protection level decides the result, no score is produced and `risk.score` is `null`. How the families and the score are produced isn't published; use them to explain results to the team, never to the denied person.

## Dry-run evaluations

`POST /v1/evaluations/dry-run` runs a claim through the full evaluation and returns the result without creating a claim, an evaluation or an outcome. It takes the same input and adds `inputs` to the response. It uses credits, like the Playground in the dashboard, and has its own rate limit. Use it to prove an integration or a policy on a specific request.

## Every evaluation is billed

Evaluations, evaluations on benefits in observe mode, and dry-run evaluations all use credits. A retry with the same idempotency key returns the original response and uses no more credits. Replays and simulations reuse retained evaluations and use none.

Read more: https://docs.abusezero.com/docs/concepts/evaluations and https://docs.abusezero.com/docs/api-reference/evaluations
