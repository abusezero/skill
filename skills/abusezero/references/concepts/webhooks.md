# Webhooks

Webhooks send AbuseZero events to HTTPS endpoints the workspace adds: each completed or skipped evaluation, each outcome change, list changes, finished imports, exports and deletions, and account events such as low credits or a failed payment. They suit products that act on results in their own systems, and agents that have a public address. Agents without one use the events feed instead: `references/concepts/monitoring.md`.

## How delivery works

- **Signed.** Every request carries the `abusezero-webhook-id`, `abusezero-webhook-timestamp` and `abusezero-webhook-signature` headers. The endpoint verifies the signature on the raw body with its signing secret (`whsk_…`) before parsing. Each endpoint has its own secret.
- **At least once.** A retry, a resend or a network failure after the endpoint replied can bring the same event again, always with the same `id`. Skip an `id` already handled.
- **Out of order is possible.** Act on the state each object carries, such as an outcome's `state`, not on arrival order.
- **Reply fast.** The endpoint replies `2xx` within 10 seconds, then processes the event from its own queue. A slower reply counts as a failed attempt and is retried. Redirects aren't followed.
- **Retries.** Failed attempts are retried on a schedule. An endpoint whose counted deliveries all fail for several days is disabled (`disabled_reason: "failures"`), and deliveries that weren't sent while it was disabled show `not_sent`.
- **Public addresses only.** AbuseZero sends only to HTTPS URLs on public host names, and doesn't send from a fixed list of addresses: check signatures instead of filtering by address.
- **Included on every plan.** Deliveries never use credits. Resends and test events each have an hourly limit per endpoint, and deliveries a daily limit per workspace; past the daily limit, the rest of that day's deliveries end as `not_sent` with `daily_limit`. Read the current numbers on https://docs.abusezero.com/docs/concepts/webhooks#deliveries-and-limits.
- **AbuseZero's own format.** Payloads come only from AbuseZero's public envelopes. New event types can be added within `v1`, so the endpoint replies `2xx` to types it doesn't handle.

## Endpoints

| Field | Meaning |
|---|---|
| `url` | An HTTPS URL on a public host name. The URL is the endpoint's only identifier. |
| `events` | The event types it receives: `references/tables/webhook-events.md`. |
| `benefits` | Optional: only events for these benefits. Empty means every benefit. |
| `denied_only` | Whether `evaluation.completed` is sent only when the result is `deny`. |
| `status` | `enabled` or `disabled`. A disabled endpoint receives nothing but test events; `disabled_reason` says why (`manual`, `failures` or `benefits_deleted`). |
| `revision` | Increases with every change. Updates send the current one. |

A workspace can have a limited number of endpoints. Changing an endpoint's URL runs the same address check as a new endpoint and emails the workspace owner and admins.

## Signing secrets

Adding an endpoint returns its signing secret once, in `secret`, with `operations:configuration`. After that, reading or rotating it needs `operations:management` over the owner's or an admin's sign-in, and every read is recorded in the audit trail. After a rotation, requests are signed with both the old and the new secret for a while, so deploy the new one beside the old one, then remove the old one. `references/playbooks/receive-webhooks.md` has the steps and code.

## Scopes

| Task | Scope |
|---|---|
| List and read endpoints and deliveries, read today's deliveries against the daily limit | `operations:general` |
| Send a test event, resend a delivery | `operations:general` (over a person's sign-in, the owner or admin role) |
| Add an endpoint, change its URL, events or benefits, enable, disable or delete it | `operations:configuration` |
| Get the signing secret once, in the response that adds the endpoint | `operations:configuration` |
| Show the signing secret again, or rotate it | `operations:management` |
| Get account events by webhook | `operations:configuration` |

The exact actions are in `references/tables/actions.md`.

## Reading deliveries

Every delivery records the URL it was created for, the event body, the headers, each attempt with its status code or error, and the first part of the endpoint's reply. List them with `GET /v1/webhook-deliveries?endpoint_id=…`, filtered by `status`, `type` or `event_id`, or `abusezero webhook-deliveries list --endpoint-id <id>`. Delivery errors are explained in `references/tables/errors.md`.

Read more: https://docs.abusezero.com/docs/concepts/webhooks and https://docs.abusezero.com/docs/api-reference/webhook-events
