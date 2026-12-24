# Monitoring

Nobody has to watch AbuseZero all the time: emails go to the people who need them, and the person can ask you what happened at any moment. When you want to keep watch yourself, these are the reads.

## Two status reads

| Read | Holds | Use it |
|---|---|---|
| Account status | Credits, plan, limits, whether auto-reload is on, and whether the workspace is suspended | Before buying, before a heavy test, and whenever evaluations are skipped |
| Integration status | Whether keys work, the browser script is seen, evaluations flow, outcomes are reported, webhooks deliver and credits are fine | After every setup change, and as the first step of every "is it working?" question |

Both need `operations:general`, so any key with it can read them: `GET /v1/account-status` and `GET /v1/integration-status`, the MCP tools `abusezero_get_account_status` and `abusezero_get_integration_status`, the CLI's `account-status get` and `integration-status get`, and the Node.js SDK's `accountStatus()` and `integrationStatus()`.

## Events, as they happen

Account events reach an agent in real time when it wants them:

- **The events feed**, `GET /v1/events`: a cursor-paged list of account events, with a wait option that holds the request open until the next event arrives. The AbuseZero CLI follows it with `abusezero events --follow`, and the AbuseZero MCP server has it as a tool. Use it when you have no public address. One worker that follows the feed is enough for a workspace. When a read is refused with `429` or `503`, wait for `Retry-After`, then read again with the same cursor.
- **Webhooks**: the same account events as webhook event types, for agents and systems with a public HTTPS address.

Account events include credits running low and running out, payments received and failed, plan changes, a suspended workspace, keys expiring and created, members joining, the daily webhook limit being reached, and ownership transfers. The exact types are in `references/tables/webhook-events.md`.

## The other reads

| Read | REST | What it shows |
|---|---|---|
| Analytics | `GET /v1/analytics` | One summary per day and result, for 1 to 90 days back |
| Benefit value | `GET /v1/analytics/value` | Delivered and Saved, in any supported currency |
| Why claims were denied | `GET /v1/analytics/denial-reasons` | Denied claims by reason, largest first |
| Request logs | `GET /v1/request-logs` | Every evaluation request, failed ones included, by the same ID as the `X-Request-ID` header |
| Audit logs | `GET /v1/audit-logs` | Every change to the workspace, who made it, and which agent, as the agent reported itself |
| Browser collection | `GET /v1/browser-collection` | The one browser protection issue that most needs fixing, and recent coverage |
| Outcomes | `GET /v1/outcomes` | Claims awaiting an outcome, overdue or `outcome_unknown` |
| Webhook deliveries | `GET /v1/webhook-deliveries` | Every delivery, its attempts and errors |

Reading audit logs over a person's sign-in needs the member permission to manage integrations, lists and imports.

## A scheduled check

A small job that runs every hour and alerts the team when something needs attention catches problems before the product's users do. It reads integration status, browser collection's issue, overdue outcomes and skipped evaluations. `references/playbooks/monitor-the-integration.md` has the code.

## Every request has an ID

Every response carries an `X-Request-ID` header, and every error repeats it as `request_id`. Log it with every call, together with the error code. Support needs it, and request logs are keyed by it.

Read more: https://docs.abusezero.com/docs/guides/monitor-your-integration
