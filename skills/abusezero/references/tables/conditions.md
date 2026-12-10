# Conditions for rules in custom policies

The conditions a rule in a custom policy can use, 12 in all, plus one for each custom identifier you register. These are the only conditions: AbuseZero manages everything else through the protection levels. The live list is `GET https://api.abusezero.com/v1/public/conditions`, which needs no key; `GET /v1/policy-signals` lists them for your workspace, with your custom identifiers' conditions.

| Condition | Label | Group | Type | Values |
|---|---|---|---|---|
| `email.verified` | Email verified by your app | Identity | boolean |  |
| `email.disposable` | Disposable email address | Identity | boolean |  |
| `phone.verified` | Phone verified by your app | Identity | boolean |  |
| `user.prior_claims` | Earlier claims by this user | Benefit history | number | A whole number from 0 |
| `email.prior_claims` | Earlier claims with this email | Benefit history | number | A whole number from 0 |
| `device.prior_claims` | Earlier claims from this device | Benefit history | number | A whole number from 0 |
| `payment.prior_claims` | Earlier claims with this payment method | Benefit history | number | A whole number from 0 |
| `phone.prior_claims` | Earlier claims with this phone | Benefit history | number | A whole number from 0 |
| `network.risk` | Network risk | Network | string | One of `low`, `elevated`, `high` |
| `network.anonymous` | Anonymous network | Network | boolean |  |
| `network.repeat_attempts` | Recent attempts from this network | Network | number | A whole number from 0 |
| `network.country` | Network country (ISO code) | Network | string |  |
| `custom.<key>.prior_outcomes` | Earlier claims with your custom identifier `<key>` | Benefit history | number | A whole number from 0. Exists once the custom identifier is registered. |

## Operators

A condition compares with one of these operators: `eq`, `neq`, `gte`, `gt`, `lte`, `lt`, `is_missing`, `is_unknown`, `is_unavailable`. `is_missing`, `is_unknown` and `is_unavailable` take no value.

See [Custom policy definition](https://docs.abusezero.com/docs/api-reference/policies#custom-policy-definition) for how rules, conditions and alternatives are written, and `references/concepts/custom-policies.md` for how they run.
