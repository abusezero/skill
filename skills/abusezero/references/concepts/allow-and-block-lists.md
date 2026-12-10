# Allow and block lists

Allow and block lists decide specific claims outright. An allow list entry allows every claim it matches. A block list entry denies every claim it matches. The policy doesn't change.

Use them for decisions already made before a claim arrives: a partner's team always gets its trial, the QA accounts are never blocked, a domain behind a wave of repeat claims is stopped today.

## What AbuseZero handles

- **Final for matching claims.** A matching entry decides the claim whatever the policy says. An allow entry allows a claim even when the same person claimed before. When a claim matches both an allow and a block entry, the block entry wins.
- **One entry per value.** Each value is listed once in a workspace, on one list. Adding a listed value keeps its entry and says which list it's on.
- **Edit in place.** Move an entry to the other list, or change its benefits, reason or expiry, without removing it. Its value and type can't change.
- **Overlap warnings.** When an entry can't take effect, such as an allowed address at a blocked domain, the response carries a warning.
- **Immediate.** Entries apply to new evaluations as soon as they're saved.
- **Matched like evaluations match.** Each value is matched exactly as evaluations match identifiers.
- **Expiry.** An exact time or a number of days. Expired entries stop matching and leave the list.
- **Bulk.** Up to 50 values in one request, each with its own result.
- **Audited.** Every entry carries a reason, and every change is in the audit log.

## Fields

| Field | Values |
|---|---|
| `kind` | `allow` or `block` |
| `type` | `email`, `domain`, `ip`, `user` (the product's user ID, as sent in `subject.external_id`) or `device_id` (as sent in `identifiers.device_id`) |
| `value` or `values` | One value, or up to 50. Each up to 254 characters. |
| `benefit_ids` | The benefits it applies to. Empty means every benefit, including later ones. |
| `reason` | 3 to 500 characters. Write one the team will understand in a year. |
| `expires_at` or `expires_in_days` | An exact time, or 1 to 3,650 days. Neither means it never expires. |

```json
{
  "kind": "block",
  "type": "domain",
  "value": "example.net",
  "benefit_ids": [],
  "reason": "Repeat trial claims traced to this domain",
  "expires_in_days": 30
}
```

## When to use a list, and when not

| Situation | Use |
|---|---|
| One real person was denied and should get the benefit from now on | An allow entry for their `email` or `user`, on that benefit |
| The product delivered one denied claim anyway | A grant after a deny (`references/concepts/outcomes.md`), not a list |
| A QA or partner team must never be blocked | Allow entries for their emails, with an expiry when the arrangement ends |
| A domain or device is behind obvious repeat claims | A block entry, with a reason and usually an expiry |
| A whole kind of claim should be treated differently | A rule in a custom policy, tested first |

Never add a broad allow entry, such as a whole public email domain, to make denials disappear. Find out why claims are denied first: `references/troubleshooting.md`.

## Calls

| Task | REST | CLI | MCP tool | Scope |
|---|---|---|---|---|
| List entries | `GET /v1/access-lists` | `abusezero access-lists list` | `abusezero_list_access_lists` | `operations:general` |
| Add entries | `POST /v1/access-lists` | `abusezero access-lists add` | `abusezero_add_access_list_entry` | `operations:configuration` |
| Update an entry | `PATCH /v1/access-lists/{id}` | `abusezero access-lists update <id>` | `abusezero_update_access_list_entry` | `operations:configuration` |
| Remove an entry (permanent) | `DELETE /v1/access-lists/{id}` | `abusezero access-lists delete <id>` | `abusezero_delete_access_list_entry` | `operations:configuration` |

```bash
npx abusezero@latest access-lists add --kind allow --type email --value jordan@example.com --reason "Verified customer, approved by support"
```

Every change is also sent to webhook endpoints as `access_list_entry.created`, `access_list_entry.updated` or `access_list_entry.deleted`.

Read more: https://docs.abusezero.com/docs/concepts/allow-and-block-lists
