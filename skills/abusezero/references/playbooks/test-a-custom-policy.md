# Test a custom policy before it decides live claims

A change to protection reaches real people. Prove it on the product's own traffic first, then switch it on. Read `references/concepts/custom-policies.md` first.

## 1. Create the change as a new policy

A policy decides nothing until a benefit uses it, so create the change as its own policy, built on the level the benefit uses now:

```ts
await abusezero.createPolicy({
  name: "Balanced with device limit",
  key: "balanced_device_limit",
  definition: {
    base: "balanced",
    default_result: "allow",
    rules: [
      {
        id: "repeat_device",
        name: "Repeat device",
        result: "deny",
        when: { signal: "device.prior_claims", operator: "gte", value: 2 },
      },
    ],
  },
}, "create-policy-balanced-device-limit");
```

To start from an existing policy, duplicate it (`POST /v1/policies/{id}/duplicate`) and change the copy. Conditions are only the ones in `references/tables/conditions.md`.

## 2. Replay it against past traffic

A replay runs the benefit's recent evaluations through the policy and shows which results would change. It uses no credits and changes nothing.

```ts
const replay = await abusezero.replay({ benefit_id: "81251076013235739558", policy_key: "balanced_device_limit" });
```

`limit` says how many recent evaluations it covered. Count the entries where `changed` is `true`, then open a few of those evaluations and check that each new result is the one the person wants. Report the numbers to the person: "Of the last 500 claims, 23 would now be denied; 21 of them reused a device already linked to two claims."

## 3. Simulate it in sequence

A simulation runs the recent claims in order, from an empty history, as if they had arrived under the policy. Each claim it allows counts toward the ones after it. It also uses no credits.

```ts
const simulation = await abusezero.simulate({ benefit_id: "81251076013235739558", policy_key: "balanced_device_limit" });
```

## 4. Run dry-run evaluations of specific claims

For a claim the person cares about, run a dry-run evaluation. It runs the full evaluation without recording anything, uses credits, and shows the `inputs` it received. It uses the benefit's current policy, so run it after the switch in step 5 too.

```ts
const dryRun = await abusezero.dryRunEvaluation({
  benefit: "pro_trial",
  claim_id: "dry_run_0001",
  subject: { external_id: "user_4821", email: "jordan@example.com", email_verified: true },
}, "dry_run_0001");
```

## 5. Observe, then protect

Move the benefit to the policy in observe mode. Every claim is allowed, and each evaluation records what the policy decided as `observed_result`:

```ts
await saveBenefit("81251076013235739558", { policy_key: "balanced_device_limit", protection_mode: "observe" });
```

(`saveBenefit` reads the benefit and sends its name, policy key, mode and current `revision`, leaving the configuration as it is: `references/examples/code.md`.) Compare `observed_result` with what the person expects for as long as you agreed, then switch:

```ts
await saveBenefit("81251076013235739558", { protection_mode: "protect" });
```

Observe mode allows every claim, so keep it only as long as the comparison needs.

## 6. Verify and record

Read an evaluation made after the switch: `mode` is `protect`, `policy.id` is the new policy and `policy.version` its current version. Evaluations from before keep the earlier policy. Update the AGENTS.md note.

## The ready-made MCP workflow

The AbuseZero MCP server offers `simulate_policy_change`, with `policy_id` and `benefit_id`: a ready-made workflow that proposes a change to a policy, makes it on a copy and replays the benefit's recent evaluations against the copy. It asks before saving anything and changes the original only when the person agrees.

Read more: https://docs.abusezero.com/docs/guides/test-changes-safely
