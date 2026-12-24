# Code examples

The same tasks with the AbuseZero Node.js SDK, the AbuseZero Python SDK, the AbuseZero Go SDK, the AbuseZero PHP SDK, the AbuseZero Ruby SDK, the AbuseZero REST API with curl, the AbuseZero MCP server and the AbuseZero CLI. Example IDs are made up; replace them with real ones. Example IP addresses come from ranges reserved for documentation, which real calls refuse with `IP_NOT_ROUTABLE`: send the visitor's public address.

## Node.js SDK

### Create the client

```ts title="lib/abusezero.ts"
import { AbuseZero } from "abusezero/server";

export const abusezero = new AbuseZero({
  key: process.env.ABUSEZERO_SECRET_KEY!,
  outage: "throw",
});
```

### Evaluate a claim in a route handler

```ts title="app/api/trial/route.ts"
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });
// Your own helper: the visitor's IP as your trusted proxy chain reports it, never a header the visitor could set.
declare function clientIp(request: Request): string | undefined;

export async function POST(request: Request) {
  const { trialId, userId, email, deviceToken } = await request.clone().json() as { trialId: string; userId: string; email: string; deviceToken: string };
  const evaluation = await abusezero.evaluate(
    {
      benefit: "pro_trial",
      claim_id: trialId,
      subject: { external_id: userId, email, email_verified: true },
      context: { ip: clientIp(request) }, // The visitor's IP from your trusted proxy chain, never a header the visitor could set.
      identifiers: { device_token: deviceToken },
    },
    `evaluate-${trialId}`,
    { request },
  );

  if ("status" in evaluation) return Response.json({ started: false, reason: "skipped" });
  if (evaluation.result === "deny") return Response.json({ started: false });
  // Grant the trial in the product here.
  return Response.json({ started: true });
}
```

Read the visitor's address from the proxy the product trusts; the forwarded header shown is only an example.

### Report an outcome

```ts
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

await abusezero.outcome("28246939589182284548", { outcome: "granted" }, "outcome-trial_8f2d41");
await abusezero.outcome("28246939589182284548", { outcome: "reversed", reason: "Refunded and trial ended early" }, "outcome-trial_8f2d41-reversed");
```

### Run a dry-run evaluation

```ts
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

const dryRun = await abusezero.dryRunEvaluation({
  benefit: "pro_trial",
  claim_id: "dry_run_0001",
  subject: { external_id: "user_4821", email: "jordan@example.com", email_verified: true },
}, "dry_run_0001");
console.log(dryRun);
```

### Handle errors

```ts
import { AbuseZero, AbuseZeroError } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

try {
  await abusezero.createBenefit({ name: "Pro trial", key: "pro_trial", policy_key: "balanced", protection_mode: "observe", config: { eligibility: { kind: "once" } } }, "benefit:pro_trial");
} catch (error) {
  if (error instanceof AbuseZeroError && error.retryable) {
    // Retry later with the same idempotency key. Keep error.requestId for support.
  }
  throw error;
}
```

### Change a benefit with its current revision

```ts title="lib/save-benefit.ts"
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

type Benefit = {
  name: string;
  policy: string;
  mode: "protect" | "observe";
  revision: number;
};

export async function saveBenefit(
  benefitId: string,
  changes: { policy_key?: string; protection_mode?: "protect" | "observe" },
) {
  const benefit = await abusezero.getBenefit(benefitId) as Benefit;
  const policy = await abusezero.getPolicy(benefit.policy) as { key: string };
  // Leave config out to keep it, or send only the configuration fields to change.
  return abusezero.updateBenefit(benefitId, {
    name: benefit.name,
    policy_key: changes.policy_key ?? policy.key,
    protection_mode: changes.protection_mode ?? benefit.mode,
    revision: benefit.revision,
  }, `benefit:${benefitId}:revision:${benefit.revision}`);
}
```

### Verify webhooks in a Next.js route handler

```ts title="app/api/webhooks/abusezero/route.ts"
import { verifyWebhook, WebhookVerificationError } from "abusezero/server";
import { enqueue } from "@/lib/jobs";

export async function POST(request: Request) {
  const payload = await request.text();
  let event;
  try {
    event = verifyWebhook({ payload, headers: request.headers, secret: process.env.ABUSEZERO_WEBHOOK_SECRET! });
  } catch (error) {
    if (error instanceof WebhookVerificationError) return new Response(null, { status: 400 });
    throw error;
  }
  await enqueue("abusezero-event", event); // The product's own queue. Handle the event after replying.
  return new Response(null, { status: 204 });
}
```

### Verify webhooks in Express

```ts title="server/webhooks.ts"
import express from "express";
import { verifyWebhook, WebhookVerificationError } from "abusezero/server";
import { enqueue } from "@/lib/jobs";

export const webhooks = express.Router();

webhooks.post("/webhooks/abusezero", express.raw({ type: "application/json" }), async (req, res) => {
  let event;
  try {
    event = verifyWebhook({ payload: req.body, headers: req.headers, secret: process.env.ABUSEZERO_WEBHOOK_SECRET! });
  } catch (error) {
    if (error instanceof WebhookVerificationError) return res.sendStatus(400);
    throw error;
  }
  await enqueue("abusezero-event", event);
  res.sendStatus(204);
});
```

`enqueue` stands for the product's own job queue.

### Import claim history

```ts
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

const job = await abusezero.importClaimHistory(
  {
    benefit: "pro_trial",
    time_zone: "Europe/London",
    file_name: "trials-2025",
    rows: [
      { subject: { external_id: "user_1093", email: "alex@example.com" }, granted_on: "2026-01-14", granted_time: "09:30", claim_id: "trial_5521" },
      { subject: { external_id: "user_2210", email: "sam@example.com" }, granted_on: "2026-02-03", claim_id: "trial_5602" },
    ],
  },
  "import-trials-batch-0001",
);
console.log(job);
```

### Delete a user's history

```ts
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

const dryRun = await abusezero.dryRunDataDeletion({
  selector: { kind: "subject", user: "user_4821", email: false },
});
console.log(dryRun);

const deletion = await abusezero.requestDataDeletion({
  selector: { kind: "subject", user: "user_4821", email: false },
}, "delete-user-4821");
console.log(deletion);
```

### Call any endpoint

```ts
import { AbuseZero } from "abusezero/server";

const abusezero = new AbuseZero({ key: process.env.ABUSEZERO_SECRET_KEY!, outage: "throw" });

const delivery = await abusezero.call("/v1/webhook-endpoints/18327340780622288224/test", {
  method: "POST",
  input: { type: "evaluation.completed" },
  idempotencyKey: "webhook-test-2026-10-31",
});
const conditions = await abusezero.call("/v1/policy-signals");
console.log(delivery, conditions);
```

### Collect the device token in the browser

```ts title="app/trial-form.ts"
import { init, observe } from "abusezero/browser";

init({ key: "pk_…" });

export async function submitTrial(trialId: string) {
  const { deviceToken } = await observe({ key: "pk_…", claimId: trialId });
  await fetch("/api/trial", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ trialId, deviceToken }) });
}
```

## REST API with curl

### Evaluate a claim

```bash
curl https://api.abusezero.com/v1/evaluations \
  -H "Authorization: Bearer $ABUSEZERO_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: evaluate-trial_8f2d41" \
  -d '{
    "benefit": "pro_trial",
    "claim_id": "trial_8f2d41",
    "subject": { "external_id": "user_4821", "email": "jordan@example.com", "email_verified": true },
    "context": { "ip": "203.0.113.42" },
    "identifiers": { "device_token": "<deviceToken from the browser>" }
  }'
```

### Report an outcome

```bash
curl https://api.abusezero.com/v1/evaluations/28246939589182284548/outcome \
  -H "Authorization: Bearer $ABUSEZERO_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: outcome-trial_8f2d41" \
  -d '{ "outcome": "granted" }'
```

### Run a dry-run evaluation

```bash
curl https://api.abusezero.com/v1/evaluations/dry-run \
  -H "Authorization: Bearer $ABUSEZERO_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: dry_run_0001" \
  -d '{
    "benefit": "pro_trial",
    "claim_id": "dry_run_0001",
    "subject": { "external_id": "user_4821", "email": "jordan@example.com", "email_verified": true }
  }'
```

### Replay a policy against past traffic

```bash
curl https://api.abusezero.com/v1/replays \
  -H "Authorization: Bearer $ABUSEZERO_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "benefit_id": "81251076013235739558", "policy_key": "balanced_device_limit" }'
```

### Use an OAuth access token

```bash
curl https://api.abusezero.com/v1/benefits \
  -H "Authorization: Bearer $ABUSEZERO_ACCESS_TOKEN" \
  -H "AbuseZero-Workspace: 59670872302871291997"
```

### Read public information, with no key

```bash
curl -s https://api.abusezero.com/v1/public/versions
curl -s https://api.abusezero.com/v1/public/pricing
curl -s https://api.abusezero.com/v1/public/docs/quickstart
curl -s https://api.abusezero.com/v1/public/errors
```

## Verify webhooks in another language

In Python, use the SDK instead: `verify_webhook(payload=raw_body, headers=headers, secret=[current_secret, previous_secret])` from `abusezero` returns the event or raises `WebhookVerificationError`. In Go, `abusezero.VerifyWebhook(rawBody, r.Header, []string{currentSecret, previousSecret}, 300*time.Second, time.Now())` returns the event or an error. In PHP, `AbuseZero\Helpers::verifyWebhook($rawBody, $headers, [$currentSecret, $previousSecret])` returns the event or throws `AbuseZero\WebhookVerificationError`. In Ruby, `AbuseZero.verify_webhook(payload: raw_body, headers: headers, secret: [current_secret, previous_secret])` returns the event or raises `AbuseZero::WebhookVerificationError`. In any other language, verify by hand. Every request carries `abusezero-webhook-id`, `abusezero-webhook-timestamp` and `abusezero-webhook-signature`. The signed content is `{id}.{timestamp}.{raw body}`; the key is the signing secret without its `whsk_` prefix, decoded from base64 (exactly 32 bytes); the signature is HMAC-SHA256, base64-encoded, and the header holds one or more space-separated values each starting with `v1,`. Refuse a timestamp more than 5 minutes from the server's clock, compare in constant time, then check the body's `id` matches the header.

```python title="Without an SDK: abusezero_webhooks.py"
import base64, binascii, hashlib, hmac, json, time

def webhook_key(secret: str) -> bytes:
    secret = secret.strip()
    try:
        key = base64.b64decode(secret.removeprefix("whsk_"), validate=True) if secret.startswith("whsk_") else b""
    except binascii.Error:
        key = b""
    if len(key) != 32:
        raise RuntimeError("Set the endpoint's complete whsk_ signing secret.")
    return key

def verify_abusezero_webhook(body: bytes, headers, secret: str, tolerance: int = 300) -> dict:
    key = webhook_key(secret)
    if tolerance < 0:
        raise RuntimeError("Set the tolerance to 0 or more seconds.")
    event_id = headers["abusezero-webhook-id"]
    timestamp = headers["abusezero-webhook-timestamp"]
    if abs(time.time() - int(timestamp)) > tolerance:
        raise ValueError("The webhook timestamp is outside the tolerance.")
    signed = f"{event_id}.{timestamp}.".encode() + body
    expected = base64.b64encode(hmac.new(key, signed, hashlib.sha256).digest()).decode()
    offered = [value[3:] for value in headers["abusezero-webhook-signature"].split(" ") if value.startswith("v1,")]
    if not any(hmac.compare_digest(expected, value) for value in offered):
        raise ValueError("The webhook signature doesn't match.")
    event = json.loads(body)
    if event.get("id") != event_id:
        raise ValueError("The webhook body doesn't match its headers.")
    return event
```

## MCP server

Connect the remote server, named `abusezero`. Most apps take `url` under `mcpServers`; others name the field `serverUrl` or `httpUrl`, list servers under `servers` with `"type": "http"`, or add servers in their settings or with a command. Check the app's MCP settings.

```json
{
  "mcpServers": {
    "abusezero": { "url": "https://mcp.abusezero.com/mcp" }
  }
}
```

Or the local server, which uses the CLI's sign-in and needs Node.js 22 or later:

```json
{
  "mcpServers": {
    "abusezero": { "command": "npx", "args": ["-y", "abusezero@latest", "mcp"] }
  }
}
```

On Windows, if the app can't find `npx`, use `"command": "cmd"` with `"args": ["/c", "npx", "-y", "abusezero@latest", "mcp"]`.

A signed-in connection with one workspace uses it automatically. Otherwise, call `abusezero_list_workspaces`, then `abusezero_select_workspace` with `{ "workspace_id": "23242363925858861765" }`. The choice is remembered for the connection. Tool inputs are the REST endpoint's request fields, path IDs included, and every change takes an `idempotency_key`:

```json
{
  "name": "abusezero_report_outcome",
  "arguments": { "id": "28246939589182284548", "outcome": "granted", "idempotency_key": "outcome-trial_8f2d41" }
}
```

Results carry the result as JSON in the text, and the REST API's envelope in `structuredContent` with its `request_id`. Errors set `isError`: the text reads `CODE: message` with the request ID, and `structuredContent` carries the error envelope.

## CLI

```bash
npx abusezero@latest login
npx abusezero@latest workspaces list --output table
npx abusezero@latest workspaces use 23242363925858861765
npx abusezero@latest benefits list --output table
npx abusezero@latest benefits create --input benefit.json
npx abusezero@latest evaluations list --result deny --days 7 --output table
npx abusezero@latest evaluations get 28246939589182284548
npx abusezero@latest evaluations dry-run --benefit pro_trial --claim-id dry_run_0001 --subject '{"external_id":"user_4821","email":"jordan@example.com"}'
npx abusezero@latest access-lists add --kind allow --type email --value jordan@example.com --reason "Verified customer"
npx abusezero@latest policies create --input policy.json
npx abusezero@latest simulations replay --benefit-id 81251076013235739558 --policy-key balanced_device_limit
npx abusezero@latest webhook-deliveries list --endpoint-id 50701774108339834342 --output table
npx abusezero@latest skill status
```

- IDs come after the command; fields are options in kebab case; objects take JSON; whole requests come from `--input file.json` or `--input -`.
- Every command that changes data prints its idempotency key to standard error. If it fails or you aren't sure it finished, run it again with `--idempotency-key <the same key>`.
- Permanent actions ask to type the ID. In scripts, add `--yes`.
- Output is JSON by default. Exit codes: `0` success, `1` failure, `2` invalid input, `3` sign-in needed, `4` permission denied, `5` not found, `6` conflict, `7` temporarily unavailable.
- For CI, set `ABUSEZERO_CLIENT_ID` and `ABUSEZERO_CLIENT_SECRET` of a machine client, and run `npx abusezero@latest login --machine-client` once to check it.

## Python SDK

Install the AbuseZero Python SDK with `python -m pip install abusezero`, in the project's virtual environment. It supports Python 3.11 to 3.15, with a synchronous client (`AbuseZero`), an async client (`AsyncAbuseZero`) and public clients that send no credentials. See the [AbuseZero Python SDK](https://docs.abusezero.com/docs/tools/python-sdk) guide.

```python title="evaluate.py"
import os
from abusezero import AbuseZero

client = AbuseZero(key=os.environ["ABUSEZERO_SECRET_KEY"], outage="throw")  # Create once, reuse.

def evaluate_claim(claim_id: str, email: str, device_token: str):
    return client.evaluate({
        "benefit": "pro_trial", "claim_id": claim_id,
        "subject": {"email": email}, "identifiers": {"device_token": device_token},
    }, idempotency_key="evaluate:" + claim_id)
```

Every public server operation has a method; mutations take `idempotency_key=` and path fields go in `path=`. Management operations need an OAuth access token (`access_token=` and `workspace=`), never an API key alone. Reuse the same idempotency key on a retry, and handle a skipped result (`"status" in result`) and `source: "local_outage"` before acting on allow or deny. `create_phone_hash`, `create_custom_identifier`, `incoming_request` and `verify_webhook` do the same jobs as the Node.js helpers.

## Go SDK

For a Go server, run `go get github.com/abusezero/abusezero-go` in the module (in a new folder, run `go mod init` first) and import it as `abusezero`. It supports Go 1.26 and 1.27. The [AbuseZero Go SDK](https://docs.abusezero.com/docs/tools/go-sdk) guide shows evaluation, outcomes, webhooks, retries and pagination. Use the browser SDK for observations.

```go title="evaluate.go"
package claims

import (
	"context"
	"os"

	abusezero "github.com/abusezero/abusezero-go"
)

// Create the client once at startup, reuse it, and call Close at shutdown.
func NewClient() (*abusezero.Client, error) {
	return abusezero.New(abusezero.Options{Key: os.Getenv("ABUSEZERO_SECRET_KEY"), Outage: "throw"})
}

func EvaluateClaim(ctx context.Context, client *abusezero.Client, claimID, email, deviceToken string) (any, error) {
	return client.Evaluate(ctx, abusezero.EvaluationsCreateInput{
		Benefit: "pro_trial", ClaimID: claimID,
		Subject:     abusezero.EvaluationsCreateInputSubject{Email: email},
		Identifiers: abusezero.Some(abusezero.EvaluationsCreateInputIdentifiers{DeviceToken: abusezero.Some(deviceToken)}),
	}, &abusezero.CallOptions{IdempotencyKey: "evaluate:" + claimID})
}
```

Every public server operation has a method; mutations take `CallOptions.IdempotencyKey`, and path fields go in `CallOptions.Path`. Management operations need an OAuth access token (`AccessToken` and `Workspace`), never an API key alone. `Evaluate` returns `any` holding a `map[string]any`, so assert it first (`result.(map[string]any)`). Handle a skipped result (`status: "skipped"`) and `source: "local_outage"` before acting on allow or deny. `CreatePhoneHash`, `CreateCustomIdentifier`, `IncomingRequest` and `VerifyWebhook` do the same jobs as the Node.js helpers.

## PHP SDK

Install the AbuseZero PHP SDK with `composer require abusezero/abusezero-php`. It supports PHP 8.3 to 8.6 and needs the cURL extension. Create one `AbuseZero\Client` with `key` and `outage` and reuse it (once per request under PHP-FPM, or once per long-running worker), call `evaluate()` with an idempotency key, and pass the browser's device token as `identifiers.device_token`. In the page, load the standalone browser script and call `observe()`: no npm package is needed. Verify webhooks with `AbuseZero\Helpers::verifyWebhook()`. See the [AbuseZero PHP SDK](https://docs.abusezero.com/docs/tools/php-sdk).

```php title="evaluate.php"
<?php
require __DIR__ . '/vendor/autoload.php';

$abusezero = new AbuseZero\Client(['key' => getenv('ABUSEZERO_SECRET_KEY'), 'outage' => 'throw']);
$evaluation = $abusezero->evaluate([
    'benefit' => 'pro_trial', 'claim_id' => $claimId, 'subject' => ['email' => $email],
    'context' => ['ip' => $clientIp], // The visitor's IP from your trusted proxy settings.
    'identifiers' => ['device_token' => $deviceToken],
    'request' => ['method' => $method, 'url' => $url, 'headers' => $headers],
], idempotencyKey: "claim:{$claimId}");
// Check status first (skipped), then source (local_outage), then result.
```

Every public server operation has a method: pass input fields in the input array, path fields such as `id` in the second argument, and the idempotency key in the third or as `idempotencyKey:`. Management operations need an OAuth access token (`accessToken` and `workspace`), never an API key alone. Handle a skipped result (`status` is `skipped`) and `source` of `local_outage` before acting on allow or deny. `Helpers::createPhoneHash`, `Helpers::createCustomIdentifier`, `Helpers::incomingRequest` and `Helpers::verifyWebhook` do the same jobs as the Node.js helpers.

## Ruby SDK

Install the AbuseZero Ruby SDK with `gem install abusezero`, or add `gem 'abusezero', '~> 0.4'` to the Gemfile. It supports Ruby 3.3 to 4.0, with `AbuseZero::Client` and `AbuseZero::PublicClient`, which sends no credentials. A client sends one request at a time, so give each server thread its own. See the [AbuseZero Ruby SDK](https://docs.abusezero.com/docs/tools/ruby-sdk) guide.

```ruby title="evaluate.rb"
require 'abusezero'

def abusezero_client # One client per server thread, reused.
  Thread.current.thread_variable_get(:abusezero) ||
    Thread.current.thread_variable_set(:abusezero, AbuseZero::Client.new(key: ENV.fetch('ABUSEZERO_SECRET_KEY'), outage: 'throw'))
end

def evaluate_claim(claim_id, email, device_token)
  abusezero_client.evaluate({
    'benefit' => 'pro_trial', 'claim_id' => claim_id,
    'subject' => { 'email' => email }, 'identifiers' => { 'device_token' => device_token }
  }, idempotency_key: 'evaluate:' + claim_id)
end
```

Every public server operation has a method; mutations take `idempotency_key:` and path fields go in `path:`. Management operations need an OAuth access token (`access_token:` and `workspace:`), never an API key alone. Reuse the same idempotency key on a retry, and handle a skipped result (`result['status'] == 'skipped'`) and `result['source'] == 'local_outage'` before acting on allow or deny. `AbuseZero.create_phone_hash`, `AbuseZero.create_custom_identifier`, `AbuseZero.incoming_request` and `AbuseZero.verify_webhook` do the same jobs as the Node.js helpers.

Use the browser SDK for observations.
