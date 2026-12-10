# Protect the first benefit, end to end

From a connected workspace to a benefit whose every claim is evaluated before the product grants it. Read `references/concepts/benefits.md` and `references/concepts/evaluations.md` first.

## 1. Agree what to protect

Find every place the product gives something away: sign-up, trial start, credit grants, referral payouts, coupon redemption. Agree with the person which benefits to protect first, and for each: its key, how often one user may claim it, and whether delivery can fail after the evaluation. Read the plan's protected-benefit limit before creating several.

## 2. Create the benefit

```bash
npx abusezero@latest benefits create --input benefit.json
```

`--input` sends the whole request from a JSON file, or from standard input with `--input -`, on every command. A command's own `--help` lists only its own options; `npx abusezero@latest --help` lists the ones every command takes.

```json
{
  "name": "Pro trial",
  "key": "pro_trial",
  "policy_key": "balanced",
  "protection_mode": "observe",
  "config": {
    "eligibility": { "kind": "once" },
    "outcome_tracking": "assume_granted",
    "automation": "allow_safe_automation",
    "value": { "amount": 49, "currency": "USD" }
  }
}
```

Starting in `observe` lets the person see how much repeat claiming the benefit attracts before anyone is refused. Agree with them how long to observe, then switch to `protect`. If they want protection from the first claim, create it in `protect`.

## 3. Create the server's key

Create a restricted key with `operations:general` for the product's server: `POST /v1/api-keys` with `"type": "restricted"` and `"scopes": ["operations:general"]`, the MCP tool `abusezero_create_api_key` or `npx abusezero@latest api-keys create`. It needs `operations:management`, which your sign-in has and an API key never does. Its secret comes back once: write it straight into the env file, never into chat.

```bash title=".env.local"
ABUSEZERO_SECRET_KEY="rk_…"
```

Add the same variable to the hosting provider's secret settings for deployed environments, or tell the person exactly which variable to add there if you can't.

## 4. Evaluate every claim

Install the package (`npm install abusezero`) and evaluate before granting, on every claim path: `references/playbooks/evaluate-and-report-outcomes.md`. Use a stable `claim_id` per award and store the idempotency key with it.

## 5. Add browser protection

Read the publishable key, add the product's HTTPS sites to the site list, and call `observe()` on the claim page: `references/playbooks/add-the-browser-script.md`.

## 6. Report outcomes, if the benefit waits for them

With `report_outcome`, report `granted` or `not_granted` before `outcome.due_at`. With `assume_granted`, report only corrections.

## 7. Import claim history

If the product granted this benefit before AbuseZero, import those grants so earlier users are recognized from the first claim: `references/playbooks/import-claim-history.md`.

## 8. Prove it works

1. Run a dry-run evaluation with example data, and check `inputs`:

   ```bash
   npx abusezero@latest evaluations dry-run --benefit pro_trial --claim-id dry_run_0001 --subject '{"external_id":"user_test_1","email":"test1@example.com","email_verified":true}' --idempotency-key dry_run_0001
   ```

2. Run one real claim through each claim path in a test account, then read the evaluation: `result` as expected, `inputs` received for each identifier sent, `browser_data` `collected` for web claims, `policy.id` and `policy.version` as expected.
3. Claim the same benefit again as the same user with a new `claim_id`. The second evaluation is denied (in observe mode, `observed_result` is `deny`).
4. Read the integration status and fix anything it reports.

## 9. Write it down

Update the AGENTS.md note: the benefit key and mode, where evaluations are called, the variable names, which credential is used where, the dry-run command. Tell the person in a few lines what's protected, what mode it's in, and when you'll propose switching to protect.

## Go-live checklist

- Keys only on servers and in secret settings; the server uses a restricted key; pages use only the publishable key.
- Each benefit uses the intended protection level or policy, `protection_mode` is `protect`, eligibility and outcome tracking match the flow, and the Automation and AI agents option is the one agreed.
- Every claim path evaluates first; where the product grants first, the benefit can be fully taken back and a background job evaluates it at once.
- Every evaluation sends every identifier, the real visitor IP and the incoming request; `email_verified` is `true` only when verified.
- A deny shows a neutral message, and the team can see `reason.code`.
- Every site is in the site list, the Content Security Policy includes the sources under **Content Security Policy** in **Developers → Browser SDK → Script → View install code**, and browser collection shows no open issue.
- Claim history is imported and confirmed.
- The `outage` option is chosen on purpose, retries reuse the key and body, skipped evaluations have their own branch, and logs keep each `X-Request-ID`.
- The owner knows every evaluation and dry-run evaluation uses credits, and the credits and plan limits fit.
- Webhook endpoints verify signatures, reply within 10 seconds and skip handled event IDs.
- The scheduled check from `references/playbooks/monitor-the-integration.md` runs.

Read more: https://docs.abusezero.com/docs/guides/protect-a-benefit and https://docs.abusezero.com/docs/guides/go-live-checklist
