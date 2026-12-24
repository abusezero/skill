# Protection levels

Protection levels are complete policies that AbuseZero defines and maintains: **Lenient**, **Balanced** and **Strict**. Every workspace has all three. Point a benefit at one and it's protected, with no rules to write.

| Level | Key | Posture | Choose it when |
|---|---|---|---|
| Lenient | `lenient` | Favors conversion. | The benefit costs little to deliver, and a smooth claim matters most. |
| Balanced | `balanced` | Suits most products. | Starting out, or a dependable default. |
| Strict | `strict` | Favors protection. | Each claim carries a real cost, such as generous credits or a trial with paid usage. |

- **Managed by AbuseZero.** Levels can't be edited or deleted, so nobody can weaken one by accident. Editing one returns `PROTECTION_LEVEL_READ_ONLY`. What a level contains isn't published, and isn't needed: choose by posture.
- **Custom policies build on them.** A custom policy with `"base": "balanced"` adds the product's own rules on top. Duplicating a level creates a custom policy built on it.
- **Versioned.** Every evaluation records the policy and version it ran under, protection levels included.

## Choosing with the person

Ask what one wrongful claim costs and how much a slower or refused real sign-up would hurt. A low-cost benefit with a sales-led funnel suits Lenient; most products start on Balanced; credits with real compute behind them suit Strict. Then prove the choice on the product's own traffic: replay recent evaluations against the other levels (`references/playbooks/test-a-custom-policy.md`), or start the benefit in observe mode and compare `observed_result`.

## Calls

| Task | Call |
|---|---|
| See the levels | `GET /v1/policies` lists them with `kind: "managed"` beside custom policies |
| Move a benefit to a level | `PATCH /v1/benefits/{id}` with `policy_key: "strict"` and the benefit's current `revision` |
| Start a custom policy from a level | `POST /v1/policies/{id}/duplicate` |
| Compare levels on past traffic | `POST /v1/replays` with `benefit_id` and `policy_key` |

Replays and simulations have their own limit for each workspace, separate from evaluations. A few run at the same time, and the next ones wait their turn. Over the limit, they return `429` `RATE_LIMITED` with a `Retry-After` header. Replays and simulations in the dashboard don't count toward it.

Read more: https://docs.abusezero.com/docs/concepts/protection-levels
