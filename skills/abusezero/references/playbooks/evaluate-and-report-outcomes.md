# Evaluate before granting, and report outcomes

The server code every protected benefit needs. Write it once per claim path.

## 1. One client, with a chosen outage behavior

```ts title="lib/abusezero.ts"
import { AbuseZero } from "abusezero/server";

export const abusezero = new AbuseZero({
  key: process.env.ABUSEZERO_SECRET_KEY!,
  outage: "throw",
});
```

`outage` decides what `evaluate()` returns when AbuseZero can't be reached, or returns a retryable error after the SDK's own retries: `"throw"` raises an `AbuseZeroError`, `"allow"` and `"deny"` return a local result with `source: "local_outage"`. Choose it with the person: `"allow"` keeps sign-ups flowing and reconciles later; `"deny"` holds benefits with a real cost; `"throw"` fits background jobs that retry. Two cases never become a local decision, whatever the setting: a rate limit (`429`) always throws, and a skipped evaluation is AbuseZero's answer.

## 2. Evaluate the claim

```ts title="server/start-trial.ts"
import { abusezero } from "../lib/abusezero";

export async function startTrial(request: Request, user: { id: string; email: string; emailVerified: boolean }, trialId: string, ip: string, deviceToken: string) {
  const evaluation = await abusezero.evaluate(
    {
      benefit: "pro_trial",
      claim_id: trialId,
      subject: { external_id: user.id, email: user.email, email_verified: user.emailVerified },
      context: { ip },
      identifiers: { device_token: deviceToken },
    },
    `evaluate-${trialId}`,
    { request },
  );

  if ("status" in evaluation) {
    // Skipped: no allow or deny was decided. Follow the branch agreed with the person.
    return { started: false, skipped: evaluation.reason };
  }
  if (evaluation.result === "deny") {
    // Show a neutral message. Keep evaluation.reason.code for the team.
    return { started: false };
  }
  // Grant the trial here.
  return { started: true, evaluationId: evaluation.id };
}
```

- **`claim_id`** is the award's own ID in the product, such as the trial's ID. Retries of the same award use the same claim ID; a new award gets a new one.
- **The idempotency key** is tied to the attempt and stored with the claim, so every retry sends the same key and body.
- **`ip`** is the visitor's public address from the trusted proxy chain, never the server's. Leave it out when there isn't one.
- **`deviceToken`** comes from the page's `observe()`, sent unchanged whatever its status.
- **`{ request }`** is the incoming request. Server frameworks without a Fetch API `Request` send the REST API's `request` object instead.
- **A deny** shows the person a neutral message, such as "This offer isn't available for your account." Never show the reason code, the risk score or anything about why.

Over REST, the same call is `POST /v1/evaluations` with `Authorization: Bearer $ABUSEZERO_SECRET_KEY` and `Idempotency-Key`: `references/examples/code.md`.

## 3. Handle errors

| What happens | What the code does |
|---|---|
| `AbuseZeroError` with `retryable: true` | Retry later with the same key and body. Log `requestId`. |
| `RATE_LIMITED` (429) | Wait for `Retry-After`, then retry with the same key. |
| `IDEMPOTENCY_CONFLICT` | A bug: the same key was sent with a different body. Fix the code. |
| `CLAIM_CONFLICT` | The claim ID belongs to another user. Use a new claim ID per award. |
| `IP_NOT_ROUTABLE` | The IP is private or reserved. Send the visitor's public address, or none. |
| `BENEFIT_NOT_FOUND` | `benefit` must be the benefit's key, not its ID. |
| `OUTCOME_CONFLICT` on an evaluation | An earlier evaluation of this claim is waiting for an overdue report. Report it first. |

Every code is in `references/tables/errors.md`.

## 4. Report outcomes

With `report_outcome`, report once the product knows:

```ts
await abusezero.outcome(evaluation.id, { outcome: "granted" }, `outcome-${trialId}`);
await abusezero.outcome(evaluation.id, { outcome: "not_granted", reason: "Card declined at checkout" }, `outcome-${trialId}-not-granted`);
```

- Report `granted` once the user actually has the benefit, before `outcome.due_at`.
- Report `not_granted`, with a reason, when they didn't get it, so it stops counting.
- Report `reversed`, with a reason, when it was taken back later.
- Record a grant after a deny, `granted` with a `reason`, when the team delivers a denied claim anyway.

With `assume_granted`, report only `not_granted` or `reversed` corrections.

## 5. Every claim path

Repeat this for web sign-up, in-app upgrades, mobile apps and the product's own API. A path that grants without evaluating is a path abusers find.

## 6. Test it

Run the unit tests of the product with a client whose `fetch` always fails, to check the outage branch, and one real claim per path to check the rest. Then update the AGENTS.md note with each file that evaluates or reports.

Read more: https://docs.abusezero.com/docs/guides/protect-a-benefit and https://docs.abusezero.com/docs/guides/outages-and-retries
