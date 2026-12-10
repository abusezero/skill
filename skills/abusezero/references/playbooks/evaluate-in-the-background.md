# Evaluate in the background

Evaluating before granting stays the default. For a benefit the product can take back in full, it can grant first: the user continues at once, a background job evaluates the claim right away, and the product acts on the result when it arrives.

## Choose a benefit that fits

| Benefit | Pattern |
|---|---|
| Trial days, plan access, a feature | Can evaluate in the background. On `deny`, take the benefit back in full. |
| AI or API credits, payouts, referral cash, promotional codes | Evaluate before granting. They can be used up before the job has the result. |

## The steps

1. **Collect the device token** on the claim page with `observe()` and send it with the claim. The token is short-lived: `observe()` returns `expiresIn`, the seconds before it expires.
2. **Grant and add the job together**, in one database transaction, so every granted claim is evaluated. Capture now what only the request knows: the visitor's IP, user agent and the incoming request (leave out `Authorization`, `Cookie` and `Proxy-Authorization`). Store the idempotency key with the job.
3. **Start the job at once.** Don't delay or batch these jobs: a token that arrives after it expires is recorded as `expired`.
4. **Evaluate in the job** with the stored key and the stored request, using a client whose `outage` is `"throw"`: no user is waiting, so the job retries instead of deciding locally. Retryable errors (`TEMPORARILY_UNAVAILABLE`, `DEADLINE_EXCEEDED`, `EVALUATION_PENDING`, `RATE_LIMITED`) run the job again with the same key; other errors go to the team's review.
5. **On `allow`**, the benefit stays. With `report_outcome`, report `granted` right away.
6. **On `deny`**, take the benefit back in full. If the user already used part of it and the team decides to let it stand, record a grant after a deny (`granted` with a `reason`) so it counts.
7. **On a skip**, follow the agreed branch, usually holding the claim for review.

## Acting on results from a webhook

Instead of acting in the job, the product can leave the result to `evaluation.completed`: the job evaluates, and the webhook handler takes the benefit back on `deny`. The handler verifies the signature, skips event IDs it already handled, and matches the event to the claim by `claim_id`. `references/playbooks/receive-webhooks.md`.

- **The endpoint** subscribes to `evaluation.completed`, limited to this benefit.
- **`denied_only`** stays off when the handler also reports `granted` on `allow` (`report_outcome`). Turn it on only when the handler acts on `deny` alone (`assume_granted`).
- **Errors and skips stay in the job.** `evaluation.completed` isn't sent for them.

## Background evaluations and outcomes

A denied background evaluation accepts one outcome report: `granted` with a reason, on the claim's latest evaluation, while the claim has no outcome. It's recorded with `source: "override"`, counts toward eligibility, and a new evaluation of the claim returns `previously_authorized`.

Read more: https://docs.abusezero.com/docs/guides/evaluate-in-the-background
