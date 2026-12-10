# Automation and AI agents

Not all automation is abuse. AI agents sign up, start trials and claim credits for real people, and blocking every one of them turns away real customers. AbuseZero tells the two apart on every evaluation, in the same call that checks the claim.

Each benefit has exactly one setting, **Automation and AI agents** (`config.automation`), with three options:

| Option | Value | Meaning |
|---|---|---|
| **Allow safe automation and AI agents** (default) | `allow_safe_automation` | Automation and AI agents can claim this benefit. AbuseZero Automation Defense denies automation that is abusive. |
| **Allow verified AI agents only** | `allow_verified_agents` | AI agents verified by AbuseZero can claim this benefit. AbuseZero denies all other automation. |
| **Deny all automation** | `deny_all_automation` | AbuseZero denies claims from automation, including verified AI agents. |

There are no other choices: no per-agent lists, no thresholds and no automation condition in custom policies. How AbuseZero identifies agents and detects automation isn't published.

When the setting denies a claim, the reason code is `automation`, and no rule in a custom policy can undo it.

## Send the incoming request

Send the incoming request with every evaluation: the method, full URL and headers of the request the product's server received from the person or agent. The Node.js SDK builds it from a Fetch API `Request`:

```ts
const evaluation = await abusezero.evaluate(input, idempotencyKey, { request });
```

Over REST, send it as the evaluation's `request` object. On the product's pages, the browser SDK's `observe()` runs when the person submits the claim.

## Choosing with the person

- Most products keep the default: their customers' own agents may claim, and abusive automation may not.
- Allow verified AI agents only fits a benefit where agents are welcome only when AbuseZero has verified them.
- Deny all automation fits a benefit meant only for a person.

Change it with `PATCH /v1/benefits/{id}` (`config.automation`) or on **Benefits → Edit benefit**, and replay recent traffic first to see what would change.

Read more: https://docs.abusezero.com/docs/concepts/bots-and-ai-agents
