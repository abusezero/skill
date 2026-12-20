# Receive webhooks

Connect one HTTPS endpoint of the product to AbuseZero webhooks. When you finish, it receives signed events, refuses anything that isn't from AbuseZero, and handles retries without doing the same work twice. Read `references/concepts/webhooks.md` first.

## 1. Write the handler first

The signature covers the exact bytes AbuseZero sent: read the raw body, verify it, then parse. A body parsed and serialized again won't match.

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

In Node.js, `verifyWebhook()` returns the event, or throws `WebhookVerificationError` when the request isn't from AbuseZero, was changed, or is too old. It throws a `TypeError` when the secret isn't a complete `whsk_` secret: a setup error, not a bad request.

With Express, use `express.raw({ type: "application/json" })` on the route and pass `req.body`. In Python, `verify_webhook()` from the `abusezero` package does the same with the original request bytes. In Go, use `VerifyWebhook` from the Go SDK. In PHP, use `AbuseZero\Helpers::verifyWebhook($rawBody, $headers, $secret)`, which throws `AbuseZero\WebhookVerificationError` for a bad request and an `InvalidArgumentException` for an incomplete secret. In Ruby, use `AbuseZero.verify_webhook` from the Ruby SDK, which raises `AbuseZero::WebhookVerificationError` for a bad request. Other languages verify by hand: `references/examples/code.md`.

## 2. Process each event once

```ts title="jobs/abusezero-event.ts"
import type { WebhookEvent } from "abusezero/server";
import { db } from "@/lib/db";

export async function handleAbuseZeroEvent(event: WebhookEvent) {
  await db.transaction(async tx => {
    const first = await tx.insertIfAbsent("handled_abusezero_events", { id: event.id });
    if (!first) return; // Already handled.
    switch (event.type) {
      case "evaluation.completed": return onEvaluation(tx, event.data);
      case "outcome.updated": return onOutcome(tx, event.data);
      default: return; // Types the product doesn't handle.
    }
  });
}
```

- Reply `2xx` within 10 seconds, then process from the queue.
- Reply `2xx` to types the product doesn't handle.
- Act on the state each object carries, since events can arrive out of order.
- Skip test events (`test: true`) before acting on them.

## 3. Deploy the handler, then add the endpoint

Deploy the handler at a public HTTPS URL first. Then add the endpoint, with `operations:configuration`: `POST /v1/webhook-endpoints`, the MCP tool `abusezero_create_webhook_endpoint` or `npx abusezero@latest webhook-endpoints create`, with the URL, the event types and, optionally, the benefits and denied-only filter. The person can also add it in **Developers → API & Webhooks → Webhooks**.

The response that adds the endpoint carries its signing secret once, in `secret`. Write it straight into the server's secret settings as `ABUSEZERO_WEBHOOK_SECRET`, and redeploy. Never print it. A retry with the same idempotency key gets `SECRET_ALREADY_SHOWN`, not the secret. To read the secret again later, use `operations:management` over the owner's or an admin's sign-in (`GET /v1/webhook-endpoints/{id}/secret`, `abusezero_get_webhook_signing_secret` or `webhook-endpoints secret`). Without that scope, delete the endpoint and add it again.

## 4. Send a test event

```bash
npx abusezero@latest webhook-endpoints test <endpoint_id> --type evaluation.completed
```

`webhook.test` is a plain test message; any other type sends sample `data` in that event's shape with `"test": true`. Test events are free, reach disabled endpoints too, are attempted once, and have an hourly limit per endpoint.

## 5. Check the delivery

```bash
npx abusezero@latest webhook-deliveries list --endpoint-id <endpoint_id> --output table
```

The test shows as succeeded. A failed delivery shows the error and the endpoint's reply; fixes are in `references/troubleshooting.md`.

## 6. Write it down

Add the endpoint URL, the handler's file and the secret's variable name to the AGENTS.md note.

## Rotate the signing secret

Rotate when the secret may have leaked, or when someone who knew it leaves:

1. Rotate it with `operations:management` over the owner's or an admin's sign-in: `POST /v1/webhook-endpoints/{id}/rotate-secret`, the MCP tool `abusezero_rotate_webhook_signing_secret` or `webhook-endpoints rotate-secret`. The person can also use the endpoint's **⋯** menu.
2. Deploy the new secret beside the old one. For the next 24 hours, requests are signed with both, so pass both:

   ```ts
   const event = verifyWebhook({
     payload,
     headers: request.headers,
     secret: [process.env.ABUSEZERO_WEBHOOK_SECRET!, process.env.ABUSEZERO_WEBHOOK_SECRET_PREVIOUS],
   });
   ```

3. After 24 hours, delete `ABUSEZERO_WEBHOOK_SECRET_PREVIOUS` from the settings, rather than setting it empty. `verifyWebhook()` skips a secret that isn't set.

The workspace owner and admins receive an email for every rotation.

Read more: https://docs.abusezero.com/docs/guides/receive-webhooks
