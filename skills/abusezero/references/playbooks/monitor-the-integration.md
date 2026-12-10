# Monitor the integration

Answer "is everything working?" in one minute, and catch problems before the product's users do. Read `references/concepts/monitoring.md` first.

## The one-minute check

1. **Integration status.** Keys work, the browser script is seen, evaluations flow, outcomes are reported, webhooks deliver and credits are fine. Anything it flags is the first thing to fix.
2. **Account status.** Credits, plan, limits, auto-reload and suspension.
3. **Recent results.** `GET /v1/analytics` for the last days: a sudden change in the share of `deny` usually comes from a change on the product's side first: a new policy, a new benefit setting, or the identifiers the code sends.
4. **Browser collection.** `GET /v1/browser-collection`: `issue` is `null`.
5. **Outcomes.** Claims in `awaiting_outcome` past their `due_at`, or in `outcome_unknown`, mean reports aren't arriving.
6. **Failed requests.** `GET /v1/request-logs` lists failed evaluation requests with their status and error code.

Tell the person what you found in a few lines.

## A scheduled check

Add a job that runs every hour, with a server key holding `operations:general`, and alerts the team only when something needs attention:

```ts title="jobs/check-abusezero.ts"
import { abusezero } from "../lib/abusezero";

export async function checkAbuseZeroHealth(alertTeam: (message: string) => Promise<void>) {
  const browser = await abusezero.browserCollection() as { issue: string | null; issue_since: string | null };
  if (browser.issue) await alertTeam(`AbuseZero browser protection: ${browser.issue} since ${browser.issue_since}`);

  const outcomes = await abusezero.outcomes({ limit: 100 }) as { data: { state: string }[] };
  const unreported = outcomes.data.filter(outcome => outcome.state === "outcome_unknown").length;
  if (unreported) await alertTeam(`AbuseZero: ${unreported} recent outcomes were never reported`);
}
```

Add the integration status read to the same job: the Node.js SDK's `integrationStatus()`, the Python SDK's `integration_status()`, the Go SDK's `IntegrationStatus()`, the PHP SDK's `integrationStatus()`, the Ruby SDK's `integration_status()`, or `GET /v1/integration-status` from other languages. Run it once by hand: a healthy integration sends no alert. Then schedule it, beside the product's own alerts on failed AbuseZero calls.

## Events as they happen

- **Webhooks** for `evaluation.skipped`, and the account events for credits and payments, reach the team the moment they happen: `references/playbooks/receive-webhooks.md`.
- **The events feed**, `GET /v1/events` with its wait option, or `abusezero events --follow`, for an always-on agent without a public address. Keep the cursor between reads, so no event is missed or read twice.

## Log every request ID

Every response has an `X-Request-ID` header, repeated as `request_id` in errors and `requestId` on `AbuseZeroError`. Log it with every AbuseZero call and its error code. It's how request logs and AbuseZero's team find the request.

Read more: https://docs.abusezero.com/docs/guides/monitor-your-integration
