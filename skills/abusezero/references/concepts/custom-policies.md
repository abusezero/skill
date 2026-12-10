# Custom policies

A policy decides `allow` or `deny` for every claim of every benefit that uses it. Protection levels are policies AbuseZero manages. Custom policies belong to the workspace: an optional protection level to build on, the product's own rules, a risk threshold and a default result. They change without touching the product's code.

## How a claim is decided

Each step decides the claim when it matches; the rest never runs:

1. **Allow & block lists.** A matching entry decides the claim outright, whatever the policy says.
2. **The benefit's Automation and AI agents setting.** When it denies a claim, the reason is `automation`, and no rule can undo it.
3. **The policy's allow rules**, in the order listed. The first that matches allows the claim.
4. **The policy's deny rules**, in the order listed. The first that matches denies the claim.
5. **AbuseZero protection and the risk score.** The protection level the policy builds on decides what the rules don't. A claim whose AbuseZero Risk Score reaches the risk threshold is denied.
6. **The default result** decides everything else.

Allow rules always run before deny rules. AbuseZero saves a policy's allow rules ahead of its deny rules, each in the order they were sent, so the stored order is the order they run in.

## A definition

```json
{
  "base": "balanced",
  "risk_threshold": 75,
  "default_result": "allow",
  "rules": [
    {
      "id": "allow_verified_first_claims",
      "name": "Verified users with no earlier claims",
      "result": "allow",
      "when": {
        "all": [
          { "signal": "email.verified", "operator": "eq", "value": true },
          { "signal": "phone.verified", "operator": "eq", "value": true },
          { "signal": "user.prior_claims", "operator": "eq", "value": 0 }
        ]
      }
    },
    {
      "id": "deny_disposable_on_anonymous_network",
      "name": "Disposable email on an anonymous network",
      "result": "deny",
      "when": {
        "all": [
          { "signal": "email.disposable", "operator": "eq", "value": true },
          { "signal": "network.anonymous", "operator": "eq", "value": true }
        ]
      }
    }
  ]
}
```

| Field | Required | Meaning |
|---|---|---|
| `base` | No | `lenient`, `balanced` or `strict`: the protection level the policy builds on. |
| `risk_threshold` | No | A multiple of 5 from 5 to 100. Left out, the base level's threshold applies, or AbuseZero's standard threshold without a base. |
| `default_result` | Yes | `allow` or `deny`, for claims nothing else decides. |
| `rules` | Yes | Up to 50 rules. An empty array is a policy with no rules of its own. |

Each rule has an `id` (up to 64 characters, unique in the policy), a `name` the team will recognize (it appears in the reason), a `result`, a `when`, and optionally `enabled: false` to switch it off and a `note` of up to 200 characters. `when` is one condition or a group: `{ "all": [...] }` matches when every entry does, `{ "any": [...] }` when one does. A group holds 1 to 10 entries, groups nest up to two levels, and a rule has up to 10 conditions in total. The dashboard builds rules as conditions joined by **and**, each with alternatives joined by **or**, and shows deeper rules without letting them be edited there.

Conditions compare one signal with a value, such as `{ "signal": "network.risk", "operator": "eq", "value": "high" }`. The only conditions are the curated ones in `references/tables/conditions.md`, plus one per registered custom identifier. A comparison never matches a signal with no known value; act on that with `is_missing`, `is_unknown` or `is_unavailable`.

When a rule decides a claim, the reason code is `custom_policy`, with the rule's `id` as `rule`.

## What AbuseZero guarantees

- **Validation on save.** Unsupported conditions, wrong types and out-of-range numbers are refused when the policy is saved, so a broken rule never reaches a live evaluation.
- **Immutable versions.** Every change to a definition creates a new version. Evaluations record the version they ran under, and every version stays readable.
- **One meaning everywhere.** A condition means the same in live evaluations, dry-run evaluations, simulations and replays.
- **Shared.** A change applies to every benefit using the policy, for future evaluations only.
- **Safe concurrent edits.** Updates carry a `revision`. An update against an older one is refused with `POLICY_CONFLICT`.
- **A limit per workspace.** Every plan can hold the same number of custom policies; read it from the plan reads before creating many.

## Writing rules for the person

- Start from what the person can state plainly: "verified users with no earlier claims always get the trial", "never give credits to a disposable email on an anonymous network".
- Prefer the protection level for everything else. Rules are for the product's own knowledge, not a replacement for the level.
- Name each rule so the team understands the reason when they see it.
- Test every change before a benefit uses it in protect mode: `references/playbooks/test-a-custom-policy.md`.

## Calls

| Task | REST | CLI | Scope |
|---|---|---|---|
| List policies and levels | `GET /v1/policies` | `abusezero policies list` | `operations:general` |
| Create a custom policy | `POST /v1/policies` | `abusezero policies create --input policy.json` | `operations:configuration` |
| Save a new version | `PATCH /v1/policies/{id}` | `abusezero policies update <id>` | `operations:configuration` |
| Duplicate a policy | `POST /v1/policies/{id}/duplicate` | `abusezero policies duplicate <id>` | `operations:configuration` |
| Delete an unused policy (permanent) | `DELETE /v1/policies/{id}` | `abusezero policies delete <id>` | `operations:configuration` |
| Read versions | `GET /v1/policies/{id}/versions` | `abusezero policies versions <id>` | `operations:general` |
| List the conditions | `GET /v1/policy-signals` | `abusezero policies signals` | `operations:general` |

A policy that benefits still use can't be deleted (`POLICY_IN_USE`): move those benefits first. To restore an earlier version, read it and save its definition as a new version.

Read more: https://docs.abusezero.com/docs/concepts/policies-and-rules and https://docs.abusezero.com/docs/api-reference/policies
