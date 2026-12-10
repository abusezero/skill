# Webhook event types

Every event type a webhook endpoint can subscribe to, 20 in all, plus `webhook.test`, which is sent only when you ask for a test event. The live list, with an example of each event, is `GET https://api.abusezero.com/v1/public/webhook-events`, which needs no key.

Every delivery is signed. Verify the signature on the raw body before you parse it, reply `2xx` quickly, and skip an event `id` you already handled: delivery is at least once. New event types can be added within `v1`, so reply `2xx` to types you don't handle. See `references/playbooks/receive-webhooks.md`.

| Event type | Sent when | Reference |
|---|---|---|
| `evaluation.completed` | An evaluation returned allow or deny. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#evaluationcompleted) |
| `evaluation.skipped` | An evaluation didn't run, for example because the workspace is out of credits. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#evaluationskipped) |
| `outcome.updated` | An evaluation's outcome changed: reported, corrected, imported or past its due time. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#outcomeupdated) |
| `access_list_entry.created` | An allow or block list entry was added. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#access_list_entrycreated) |
| `access_list_entry.updated` | An allow or block list entry was changed. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#access_list_entryupdated) |
| `access_list_entry.deleted` | An allow or block list entry was deleted. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#access_list_entrydeleted) |
| `import.completed` | An import finished. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#importcompleted) |
| `export.completed` | An export is ready to download. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#exportcompleted) |
| `data_deletion.completed` | A user's data deletion finished. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#data_deletioncompleted) |
| `credits.low` | The workspace is running low on credits. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#creditslow) |
| `credits.exhausted` | The workspace ran out of credits. New evaluations are skipped until credits are added. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#creditsexhausted) |
| `payment.received` | A payment went through. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#paymentreceived) |
| `payment.failed` | A payment didn't go through. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#paymentfailed) |
| `plan.changed` | The workspace moved to another plan or billing period. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#planchanged) |
| `workspace.suspended` | The workspace was suspended. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#workspacesuspended) |
| `api_key.created` | A secret or restricted key was created. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#api_keycreated) |
| `api_key.expiring` | A secret or restricted key expires soon. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#api_keyexpiring) |
| `member.joined` | Someone accepted an invitation and joined the workspace. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#memberjoined) |
| `ownership_transfer.updated` | An ownership transfer started, moved to its next step, finished or ended. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#ownership_transferupdated) |
| `webhook.daily_limit_reached` | The workspace reached today's webhook delivery limit. | [Payload](https://docs.abusezero.com/docs/api-reference/webhook-events#webhookdaily_limit_reached) |
| `webhook.test` | You send a test event to an endpoint. | [Send a test event](https://docs.abusezero.com/docs/api-reference/webhook-endpoints#send-a-test-event) |
