# Error codes, skip reasons and statuses

Every error code the AbuseZero REST API returns, 159 in all, with what it means and what to do. The AbuseZero MCP server returns the same envelope in `structuredContent`, the AbuseZero CLI prints the code and request ID and exits with a matching exit code, and the AbuseZero Node.js SDK throws an `AbuseZeroError` with the same `code`. The live list is `GET https://api.abusezero.com/v1/public/errors`, which needs no key.

Every error has this shape. Branch on `error.code` and `error.retryable`, never on `error.message`, which can be reworded:

```json
{
  "error": {
    "type": "invalid_request",
    "code": "CURSOR_INVALID",
    "message": "Clear the page cursor and try again.",
    "field": "cursor",
    "retryable": false
  },
  "request_id": "82497955303157040896"
}
```

When `retryable` is `true`, retry the same request with the same idempotency key, after `Retry-After` when the response has one. Keep `request_id` for support. For the steps that diagnose each code, see `references/troubleshooting.md`.

## Invalid request

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `MALFORMED_JSON` | 400 | The body isn't valid JSON, or isn't sent as JSON. | Send a JSON object with `Content-Type: application/json`. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#invalid_field-unsupported_field-or-malformed_json) |
| `PAYLOAD_TOO_LARGE` | 413 | The body is over the size limit, or a request to the [MCP server](https://docs.abusezero.com/docs/tools/mcp#mcp-tool-behavior) has too many messages. | Send a smaller body, or fewer messages in one request. |  |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | A message to the [MCP server](https://docs.abusezero.com/docs/tools/mcp#mcp-tool-behavior) wasn't sent as JSON. | Send MCP messages as a POST with `Content-Type: application/json`. |  |
| `INVALID_FIELD` | 422 | A field is missing or has an invalid value. | Fix the field named in `error.field`. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#invalid_field-unsupported_field-or-malformed_json) |
| `UNSUPPORTED_FIELD` | 422 | The request includes a field the endpoint or MCP tool doesn't define, a rule uses an unsupported condition, or a [custom identifier](https://docs.abusezero.com/docs/concepts/custom-identifiers) isn't registered. | Remove the field, choose a supported condition, or register the custom identifier and key version in Developers → Custom identifiers first. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#invalid_field-unsupported_field-or-malformed_json) |
| `IDEMPOTENCY_KEY_REQUIRED` | 422 | A write was sent without an `Idempotency-Key` header. A key that isn't 1 to 128 printable characters with no spaces returns `INVALID_FIELD` instead, with `field` set to `idempotency_key`. | Send a new key of 1 to 128 printable characters with no spaces for each write, and the same key to retry it. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#idempotency_key_required-422) |
| `CURSOR_INVALID` | 422 | The page cursor was changed, or belongs to another list or workspace. | Clear the cursor and request the first page again. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#cursor_invalid-422) |
| `INVALID_EMAIL` | 422 | An email address isn't in a supported form. Quoted and international local parts aren't supported. `field` names where it was sent: `subject.email` on an [evaluation](https://docs.abusezero.com/docs/concepts/evaluations), `value` on an [allow or block list](https://docs.abusezero.com/docs/concepts/allow-and-block-lists). | Send an address such as `name@example.com`. |  |
| `INVALID_IP` | 422 | An IP address isn't a valid IPv4 or IPv6 address. `field` names where it was sent: `context.ip` on an evaluation, `value` on an allow or block list. | Send a valid address, or leave the IP out. |  |
| `IP_NOT_ROUTABLE` | 422 | `context.ip` is a private, loopback, documentation or other non-routable address. | Send the user's public IP address, or leave the IP out. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#ip_not_routable-422) |
| `DEVICE_TOKEN_INVALID` | 422 | `identifiers.device_token` isn't a value the browser SDK returned. | Send the browser SDK's `deviceToken` unchanged, or `unavailable:not_loaded` when the script didn't load on the page. |  |
| `DEVICE_TOKEN_SCOPE` | 422 | The [device token](https://docs.abusezero.com/docs/concepts/browser-protection) was collected for a different `claim_id`. | Collect browser data with the same claim ID you evaluate. |  |
| `BROWSER_SDK_UPGRADE_REQUIRED` | 422 | The device token came from an outdated browser SDK. | Update the browser SDK and collect new browser data. |  |
| `REASON_REQUIRED` | 422 | A `not_granted` or `reversed` [outcome](https://docs.abusezero.com/docs/concepts/outcomes) report has no `reason`, or a `granted` report on a denied evaluation has none. | Add a reason of 3 to 500 characters. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#reason_required-422) |
| `POLICY_NOT_FOUND` | 422 | A benefit names a [policy](https://docs.abusezero.com/docs/concepts/policies-and-rules) key that doesn't exist, or a policy builds on an unavailable [protection level](https://docs.abusezero.com/docs/concepts/protection-levels). | Choose an existing policy key or protection level. |  |
| `ORIGIN_NOT_ALLOWED` | 422 | A site in your site list isn't HTTPS. | List only HTTPS sites. |  |
| `INVALID_DOMAIN` | 422 | A list entry's domain isn't valid. `field` is `value`. | Use a domain such as `example.com`. |  |
| `INVALID_TIMEZONE` | 422 | A time zone isn't one AbuseZero recognizes: a benefit's calendar eligibility (`field` is `config.eligibility.timezone`) or a [workspace setting](https://docs.abusezero.com/docs/api-reference/workspace-settings) (`time_zone`). | Use an IANA time zone such as `America/New_York`. |  |
| `KEY_SCOPE` | 422 | An API key's scopes include `operations:management` or `observations:create`. | Choose `operations:general`, `operations:configuration` or both. Use an OAuth sign-in for `operations:management`. |  |
| `SCOPE_REQUIRED` | 422 | A restricted key has no scopes. | Choose at least one scope. |  |
| `KEY_SCOPES_FIXED` | 422 | Only a restricted key's scopes can change. | Create a restricted key to choose its scopes. |  |
| `INVALID_EXPIRY` | 422 | An API key's expiry is outside 1 to 3,650 days. | Choose 1 to 3,650 days, or `null` for never. |  |
| `INVALID_OAUTH_SCOPE` | 422 | A machine client's scopes aren't from the list. | Choose `operations:general`, `operations:configuration` or both. |  |
| `WEBHOOK_URL_INVALID` | 422 | A webhook endpoint's URL isn't HTTPS on a public host name. The message says why. `field` is `url`. | Use a public HTTPS URL with a host name. |  |
| `INVALID_WEBSITE` | 422 | A [workspace's](https://docs.abusezero.com/docs/api-reference/workspace-settings) `website` isn't a public `https` address. | Send an address such as `https://example.com`. |  |
| `RETENTION_UNAVAILABLE` | 422 | The plan doesn't include this [data retention](https://docs.abusezero.com/docs/api-reference/workspace-settings#change-data-retention) period. | Choose one of `data_retention.options`. |  |
| `ICON_FORMAT` | 422 | A [workspace icon](https://docs.abusezero.com/docs/api-reference/workspace-settings#upload-a-workspace-icon) upload is empty. | Send a 256 × 256 WebP image, base64-encoded. |  |
| `ICON_TOO_LARGE` | 413 | A workspace icon is over 64 KB. | Send a smaller image. |  |
| `EXPORT_PASSWORD_TOO_SHORT` | 422 | A [workspace data export's](https://docs.abusezero.com/docs/api-reference/workspace-exports) password is too short. | Use a longer password. The message gives the minimum length. |  |
| `CURRENCY_NOT_SUPPORTED` | 422 | A currency isn't one AbuseZero supports. `field` names where it was sent: `config.value.currency` on a [benefit](https://docs.abusezero.com/docs/api-reference/benefits#value), `currency` when you [read benefit value](https://docs.abusezero.com/docs/api-reference/analytics#read-benefit-value). | Use a [supported currency](https://docs.abusezero.com/docs/api-reference/benefits#supported-currencies), as a three-letter code in capitals, such as `USD`. |  |
| `INVALID_CREDIT_AMOUNT` | 422 | A [credit purchase](https://docs.abusezero.com/docs/api-reference/billing#buy-credits) amount isn't one you can buy. | Send an amount the message allows. |  |
| `PROMO_UNAVAILABLE` | 422 | A promo code can't be used for this [credit purchase](https://docs.abusezero.com/docs/api-reference/billing#buy-credits) or [plan quote](https://docs.abusezero.com/docs/api-reference/billing#get-a-quote-for-a-plan-change). | Follow the message, or send the request without `promo_code`. |  |
| `CURRENCY_MISMATCH` | 422 | A billing request names another [currency](https://docs.abusezero.com/docs/api-reference/billing#currencies) than the workspace's. `field` is `currency`. | Send the workspace's currency, which the message names, or leave `currency` out. |  |
| `INVALID_AUTO_RELOAD` | 422 | The [auto-reload](https://docs.abusezero.com/docs/api-reference/billing#set-up-or-change-auto-reload) settings aren't allowed. | Follow the message: `usage_percent` is `75`, `80` or `90`, and `amount` is one a credit purchase allows. |  |
| `INVALID_BILLING_ADDRESS` | 422 | The billing name, email or address wasn't accepted. The message says which one. | Correct it in the workspace's [billing details](https://docs.abusezero.com/docs/api-reference/billing#update-billing-details), and check the address for its country. |  |
| `INVALID_TAX_ID` | 422 | The tax ID doesn't match its type. | Check the tax ID and its type. |  |
| `INTERVAL_REQUIRED` | 422 | A plan change has no billing period. | Send `interval` as `month` or `year`. |  |
| `EXPORT_TOO_LARGE` | 422 | The export exceeds the row limit. | Narrow the date range, search or filters, then request the export again. The message gives the limit. |  |
| `BOT_TOKEN_REQUIRED` | 422 | The browser submission is missing a browser token. | Collect fresh browser data with the AbuseZero browser SDK, then retry. |  |

## Authentication

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `AUTHENTICATION_REQUIRED` | 401 | The request has no credential. | Send `Authorization: Bearer` with a key or access token. |  |
| `INVALID_API_KEY` | 401 | The key is unknown or revoked, or its workspace was deleted. | Create a new key in Developers → API & Webhooks → API keys. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#requests-fail-with-invalid_api_key-or-api_key_expired-401) |
| `API_KEY_EXPIRED` | 401 | The key passed its expiry. | Create a new key in Developers → API & Webhooks → API keys and replace the old one. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#requests-fail-with-invalid_api_key-or-api_key_expired-401) |
| `INVALID_ACCESS_TOKEN` | 401 | The OAuth access token is invalid or expired. A value that isn't a complete API key is read as an access token. | Sign in again, then retry. If you meant to send an API key, check that it was copied in full. |  |

## Permission

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `KEY_TYPE_NOT_ALLOWED` | 403 | The wrong kind of key was used: a publishable key on a server endpoint, or a server key in the browser. | Use a secret or restricted key on your server, and the publishable key in the browser. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#requests-fail-with-key_type_not_allowed-403) |
| `KEY_PERMISSION_DENIED` | 403 | The API key lacks the endpoint's scope. | Use a key with the scope named in the message. For `operations:management`, use a person's OAuth sign-in, or a machine client for [what a person approves](https://docs.abusezero.com/docs/api-reference/approval-requests#what-a-person-approves). | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#requests-fail-with-key_permission_denied-403) |
| `OAUTH_SCOPE_REQUIRED` | 403 | The access token lacks the endpoint's scope. | Authorize the scope named in the message. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#oauth-requests-fail-with-oauth_scope_required-or-permission_required-403) |
| `WORKSPACE_REQUIRED` | 403 | An OAuth request has no workspace. Over REST, it has no valid `AbuseZero-Workspace` header. Over MCP, no workspace was selected or [chosen automatically](https://docs.abusezero.com/docs/tools/mcp#choose-a-workspace). | Send a workspace ID from `GET /v1/workspaces`. Over MCP, call `abusezero_select_workspace` with one. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#oauth-requests-fail-with-workspace_required-or-workspace_access_denied-403) |
| `WORKSPACE_ACCESS_DENIED` | 403 | The credential can't reach that workspace, or the signed-in member is suspended in it. | Choose a workspace the credential belongs to. If you're suspended, contact the workspace's owner. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#oauth-requests-fail-with-workspace_required-or-workspace_access_denied-403) |
| `PERMISSION_REQUIRED` | 403 | The signed-in member lacks a permission the action needs. | Ask the workspace owner or an admin for the permission. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#oauth-requests-fail-with-oauth_scope_required-or-permission_required-403) |
| `MEMBER_SIGN_IN_REQUIRED` | 403 | The action acts for one member or follows what that member may do, such as listing machine clients, reading notifications or requesting a workspace data export, and the request used an API key or a machine client. For changes to members, invitations, machine clients and authorized apps, which need `operations:management`, an API key gets `KEY_PERMISSION_DENIED` instead, and a machine client can ask a person to [approve some of them](https://docs.abusezero.com/docs/api-reference/approval-requests#what-a-person-approves). | Use a member's OAuth sign-in, such as the AbuseZero CLI. See [Actions that need a member's own sign-in](https://docs.abusezero.com/docs/api-reference/authentication#actions-that-need-a-members-own-sign-in). |  |
| `ONBOARDING_REQUIRED` | 403 | The workspace hasn't finished setup. | Ask the workspace owner to finish onboarding in the dashboard. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#requests-fail-with-onboarding_required-403) |
| `WORKSPACE_SUSPENDED` | 403 | The workspace is suspended. Every request for it is refused, reads included, whatever the credential. | Contact support with the `request_id`. Keys and access tokens stay valid, so there is nothing to rotate. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#requests-fail-with-workspace_suspended-403) |
| `ORIGIN_NOT_REGISTERED` | 403 | The browser SDK ran on a site that isn't in your site list. | Add the site in Developers → Browser SDK. Only HTTPS sites can send browser data. |  |
| `WORKSPACE_DELETION_EXCLUDED` | 403 | A data deletion tried to delete the whole workspace. | Delete workspaces in the dashboard. |  |
| `EXPORT_APPROVAL_REQUIRED` | 403 | This connection didn't ask for this [workspace data export](https://docs.abusezero.com/docs/api-reference/workspace-exports#download-a-workspace-data-export), or nobody has approved it. | Request a new export, or use the link in the email. |  |
| `OWNER_REQUIRED` | 403 | The action needs the workspace owner: the owner's own OAuth sign-in, or a machine client that counts as the owner. A machine client counts as the owner only if the owner created it in the dashboard, or asked for it through their own agent and approved it. API keys can't use it, and neither can other members or any other machine client. See [who can use billing](https://docs.abusezero.com/docs/api-reference/billing#who-can-use-billing). | Sign in as the workspace owner, or ask the owner to do it. |  |
| `PLAN_CHANGE_IN_DASHBOARD` | 403 | The [plan change](https://docs.abusezero.com/docs/api-reference/billing#get-a-quote-for-a-plan-change) is a downgrade, a switch to monthly billing or a higher plan on a shorter billing period. | The workspace owner makes that change in Workspace settings → Subscription. |  |
| `BILLING_UNAVAILABLE` | 403 | Billing changes aren't available for this workspace. | Contact support. |  |

## Not found

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `ENDPOINT_NOT_FOUND` | 404 | No endpoint matches the method and path. | Check the method and path. |  |
| `PAGE_NOT_FOUND` | 404 | The [public API](https://docs.abusezero.com/docs/api-reference/public-api) has no docs page, help article or blog post at this path. | List the pages, then read one by its `path` or `slug`. |  |
| `APPROVAL_REQUEST_NOT_FOUND` | 404 | No [approval request](https://docs.abusezero.com/docs/api-reference/approval-requests) with this ID exists, or another connection made it. | Check the ID, and read it with the same machine client or sign-in that asked. |  |
| `BILLING_APPROVAL_LINK_NOT_FOUND` | 404 | No [billing approval link](https://docs.abusezero.com/docs/api-reference/billing#retrieve-a-billing-approval-link) with this ID exists in the workspace. | Check the ID, or make a new link. |  |
| `ONBOARDING_SESSION_NOT_FOUND` | 404 | No [onboarding session](https://docs.abusezero.com/docs/api-reference/public-api#agent-onboarding) has this ID and secret. | Start a new onboarding session. |  |
| `FEATURE_UNAVAILABLE` | 404 | This feature is unavailable. | Try again later, or [contact support](https://docs.abusezero.com/docs/api-reference/public-api#contact-support). |  |
| `HELP_CENTER_UNAVAILABLE` | 404 | The help center is unavailable. | Try again later, or [contact support](https://docs.abusezero.com/docs/api-reference/public-api#contact-support). |  |
| `RESOURCE_NOT_FOUND` | 404 | No object with this ID exists in the workspace. | Check the ID and the workspace. |  |
| `EVALUATION_NOT_FOUND` | 404 | No evaluation with this ID exists in the workspace. | Check the evaluation ID. |  |
| `BENEFIT_NOT_FOUND` | 404 | No benefit with this key or ID exists in the workspace. | Check the benefit key or ID, or create the benefit. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#benefit_not_found-404) |
| `POLICY_NOT_FOUND` | 404 | No policy with this ID or key exists in the workspace. | Check the policy ID or key. |  |
| `POLICY_VERSION_NOT_FOUND` | 404 | The policy has no such version. | List the policy's versions and choose one. |  |
| `IDENTIFIER_NOT_FOUND` | 404 | No custom identifier with this ID exists. | Check the custom identifier's ID. |  |
| `IMPORT_NOT_FOUND` | 404 | No import with this ID exists in the workspace. | Check the import ID. |  |
| `EXPORT_NOT_FOUND` | 404 | The export doesn't exist or has expired. | Request a new export. |  |
| `WEBHOOK_ENDPOINT_NOT_FOUND` | 404 | No webhook endpoint with this ID exists in the workspace. | Check the endpoint ID. |  |
| `KEY_NOT_FOUND` | 404 | No API key with this ID exists in the workspace. | Check the key ID. |  |
| `OAUTH_CLIENT_NOT_FOUND` | 404 | No machine client with this ID exists, or the signed-in member can't see it. | Check the client ID, or ask the workspace owner. |  |
| `OAUTH_GRANT_NOT_FOUND` | 404 | No authorized app with this ID belongs to the signed-in member. | List your authorized apps and check the ID. |  |
| `MEMBER_NOT_FOUND` | 404 | No member with this ID is in the workspace. | List the members and check the ID. |  |
| `INVITE_NOT_FOUND` | 404 | No invitation with this ID exists in the workspace. | List the invitations and check the ID. |  |
| `INVITATION_NOT_FOUND` | 404 | The invitation isn't pending anymore, so it can't be sent again. | Invite the person again. |  |
| `WEBHOOK_DELIVERY_NOT_FOUND` | 404 | No webhook delivery with this ID exists in the workspace, or it's older than the 30 days the delivery log keeps. | Check the delivery ID. |  |
| `PAYMENT_NOT_FOUND` | 404 | No [payment](https://docs.abusezero.com/docs/api-reference/billing#retrieve-a-payment) with this ID exists in the workspace. | Check the payment ID. |  |
| `INVOICE_NOT_FOUND` | 404 | There's no unpaid invoice to pay, or none with that number. | [List invoices](https://docs.abusezero.com/docs/api-reference/billing#list-invoices) and check the number. |  |
| `CODE_INVALID` | 404 | The custom plan code isn't valid or was already used. | Check the code for typos. |  |
| `NOTIFICATION_NOT_FOUND` | 404 | No [notification](https://docs.abusezero.com/docs/api-reference/account-and-notifications#the-notification-object) with this ID is yours in this workspace. | List your notifications and use one of their IDs. |  |
| `ICON_UPLOAD_NOT_FOUND` | 404 | No icon upload with this ID exists in the workspace. | Check the upload ID. |  |
| `FILE_UNAVAILABLE` | 404 | The requested file is no longer available. | Request a new file link. If the export has expired, request a new export first. |  |
| `BILLING_OPERATION_NOT_FOUND` | 404 | The billing request is no longer available. | Refresh Billing and start the action again. |  |
| `IMPORT_EXPIRED` | 410 | The import wasn't confirmed within 7 days of being ready to review. | Import the rows again. |  |

## Conflict

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `IDEMPOTENCY_CONFLICT` | 409 | The `Idempotency-Key` was already used with a different body. | Send the original body again with this key, or use a new key for a new request. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#idempotency_conflict-409) |
| `EVALUATION_PENDING` | 409 | An evaluation with this key is still running. | Retry with the same `Idempotency-Key`. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#temporarily_unavailable-503-deadline_exceeded-504-or-evaluation_pending-409) |
| `CLAIM_CONFLICT` | 409 | The `claim_id` already belongs to a different user. | Use a new claim ID for a different award. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#claim_conflict-409) |
| `CLAIM_PERIOD_ENDED` | 409 | The `claim_id` belongs to an earlier eligibility period and didn't receive the benefit then. | Use a new claim ID for the new period's award. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#claim_period_ended-409) |
| `OUTCOME_ALREADY_RECORDED` | 409 | An imported outcome already exists for this claim. | Reconcile the claim in your application. |  |
| `OUTCOME_CONFLICT` | 409 | The outcome can't move to the requested state, a newer evaluation replaced this one, the claim's earlier approval expired, or the external outcome ID belongs elsewhere. On a denied evaluation, only `granted` with a reason is accepted, on the claim's latest evaluation, while the claim has no other outcome. | Read the evaluation and outcome, then report the correct state. See [Outcomes](https://docs.abusezero.com/docs/api-reference/outcomes) and [Grant after a deny](https://docs.abusezero.com/docs/api-reference/outcomes#grant-after-a-deny). | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#reporting-an-outcome-fails-with-outcome_conflict-409) |
| `DEVICE_TOKEN_USED` | 409 | The device token was already used for another claim. | Collect new browser data for this claim. |  |
| `DELETION_IN_PROGRESS` | 409 | The user's history is being deleted. | Retry after the deletion finishes. |  |
| `POLICY_UNAVAILABLE` | 409 | The benefit's policy isn't available. | Assign an available policy to the benefit. |  |
| `BENEFIT_CONFLICT` | 409 | The benefit changed since you read it. | Read the benefit again and send its current `revision`. |  |
| `BENEFIT_SCOPE_FIXED` | 409 | The update changes the benefit's eligibility. | Create a separate benefit for a different eligibility period. |  |
| `POLICY_CONFLICT` | 409 | The policy changed since you read it. | Read the policy again and send its current `revision`. |  |
| `BENEFIT_KEY_TAKEN` | 409 | Another benefit already uses this key. `field` is `key`. | Choose a different benefit key. |  |
| `POLICY_KEY_TAKEN` | 409 | Another policy already uses this key. | Choose a different key. |  |
| `PLAN_LIMIT_REACHED` | 409 | The workspace has no room for another [benefit](https://docs.abusezero.com/docs/api-reference/benefits#create-a-benefit), [member](https://docs.abusezero.com/docs/api-reference/members#invite-a-member) or [custom policy](https://docs.abusezero.com/docs/api-reference/policies#create-a-policy). Nothing was created. | For a benefit or a member, make room or have the workspace owner move to a higher plan in Workspace settings → Subscription. For a custom policy, delete one you no longer use. |  |
| `POLICY_IN_USE` | 409 | Benefits still use the policy. | Move those benefits to another policy first. |  |
| `PROTECTION_LEVEL_READ_ONLY` | 409 | Protection levels can't be edited or deleted. | Duplicate the level and change the copy. |  |
| `IDENTIFIER_ALREADY_REGISTERED` | 409 | This custom identifier key and key version are already registered. `field` is `key_version`. | Register a new key version. |  |
| `IDENTIFIER_IN_USE` | 409 | A policy still uses the custom identifier. | Remove it from your policies first. |  |
| `REVISION_CONFLICT` | 409 | Your site list changed since you read it. | Read browser collection again and send its current `revision`. |  |
| `EXPORT_NOT_READY` | 409 | The export hasn't finished. | Wait until its state is complete, then download it. |  |
| `IMPORT_STATE` | 409 | The import isn't in a state that allows this step: it was already confirmed, it ended, or it isn't waiting for a file. | Read the import and follow its current state. |  |
| `IMPORT_NOT_READY` | 409 | The import isn't ready to review yet, so it can't be confirmed. | Wait until its `state` is `ready_to_review`. |  |
| `IMPORTS_IN_PROGRESS` | 409 | An import is adding its rows, which blocks a data deletion. | Retry when the import is `added`. |  |
| `WEBHOOK_ENDPOINT_DISABLED` | 409 | The webhook endpoint is disabled, so a delivery can't be sent again. | Enable the endpoint in Developers → API & Webhooks → Webhooks, then send again. |  |
| `WEBHOOK_ENDPOINT_CONFLICT` | 409 | The webhook endpoint changed since you read it. | Read the endpoint again and send its current `revision`. |  |
| `WEBHOOK_ENDPOINT_LIMIT` | 409 | The workspace already has 10 webhook endpoints. | Delete one to add another. |  |
| `WEBHOOK_ENDPOINT_NEEDS_BENEFITS` | 409 | Every benefit the endpoint was limited to was deleted, so it can't be enabled. | Choose benefits for the endpoint, then enable it. |  |
| `IDEMPOTENCY_IN_PROGRESS` | 409 | A request with this `Idempotency-Key` is still running. | Retry with the same key in a few seconds. |  |
| `SECRET_ALREADY_SHOWN` | 409 | The request already created or rolled an API key, or added a webhook endpoint, with this `Idempotency-Key`, and the secret it returned isn't shown again. The message names the record it created. | Roll or revoke that record to get a new secret, or send a new request with a new `Idempotency-Key`. For a webhook endpoint, read its signing secret with `operations:management`, or delete the endpoint and add it again. |  |
| `KEY_ALREADY_ROLLED` | 409 | The API key was already rolled. | Roll or change its replacement instead. |  |
| `KEY_NOT_EDITABLE` | 409 | The API key was revoked or expired, so it can't change. With status `422`, it's the publishable key, which never changes. | Create a new key. |  |
| `MEMBER_EXISTS` | 409 | The person you invited is already a member. | Change their role instead. |  |
| `INVITE_ENDED` | 409 | The invitation was already accepted, declined, canceled or replaced, or it expired. | List the invitations again. |  |
| `OWNER_PROTECTED` | 409 | The workspace owner's access can't change, and the owner can't be removed. | Ownership changes only through an ownership transfer in the dashboard. |  |
| `PAYMENT_METHOD_REQUIRED` | 409 | The workspace has no saved payment method that can pay for this. | Ask the workspace owner to add a card in Workspace settings → Billing, then send the request again. An agent the owner signed in can also [make a billing approval link](https://docs.abusezero.com/docs/api-reference/billing#make-a-billing-approval-link). |  |
| `PAYMENT_METHOD_PRIMARY` | 409 | The default payment method can't be removed. | [Make another one the default](https://docs.abusezero.com/docs/api-reference/billing#make-a-payment-method-the-default) first. |  |
| `PAYMENT_METHOD_UNAVAILABLE` | 409 | The payment method can't be charged, or isn't on this workspace anymore. | Choose another saved payment method. |  |
| `PAYMENT_ATTEMPTS_EXCEEDED` | 409 | The payment was tried as many times as allowed. | Try again later, or pay on the invoice's secure payment page. |  |
| `PAYMENT_NOT_RETRYABLE` | 409 | The [credit purchase](https://docs.abusezero.com/docs/api-reference/billing#retry-a-credit-purchase) is already paid or closed. | Request a new credit purchase if the credits are still needed. |  |
| `CURRENCY_UNCHANGED` | 409 | The workspace already uses this [currency](https://docs.abusezero.com/docs/api-reference/billing#change-the-currency). | Nothing to do. |  |
| `CURRENCY_NOT_SET` | 409 | The workspace hasn't made its first payment, so it has no [currency](https://docs.abusezero.com/docs/api-reference/billing#currencies) to change. | Change the currency on the payment screen before the first payment. |  |
| `CARD_REQUIRED` | 409 | The workspace pays in `INR` with no card, and UPI pays only in `INR`, so its [currency](https://docs.abusezero.com/docs/api-reference/billing#change-the-currency) can't change yet. | Ask the owner to add a card in Workspace settings → Billing, or [make a billing approval link](https://docs.abusezero.com/docs/api-reference/billing#make-a-billing-approval-link) with `kind: "add_payment_method"`. Then ask for the change again. |  |
| `RENEWAL_AGREED` | 409 | The workspace owner agreed to keep the plan when it ends, at a price in the current [currency](https://docs.abusezero.com/docs/api-reference/billing#change-the-currency). | The owner selects **Cancel renewal** in Workspace settings → Subscription. Then ask for the change again. |  |
| `CURRENCY_CHANGE_UNAVAILABLE` | 409 | The [currency](https://docs.abusezero.com/docs/api-reference/billing#change-the-currency) can't change right now. | Contact support. |  |
| `SUBSCRIPTION_PAYMENT_PENDING` | 409 | A plan change's payment is still waiting to finish. | Finish or wait for that payment, then try again. |  |
| `PROMO_QUOTE_UNAVAILABLE` | 409 | AbuseZero couldn't confirm the price with the promo code. Nothing is charged. | Try again shortly, or send the request without `promo_code`. |  |
| `QUOTE_CHANGED` | 409 | Billing, the plan or its price changed after the [quote](https://docs.abusezero.com/docs/api-reference/billing#get-a-quote-for-a-plan-change) was made, or while the request ran. | Nothing was charged. Read billing again, then send a new request with a new `Idempotency-Key`. For a plan change, get a new quote first. |  |
| `BILLING_RECONCILIATION_REQUIRED` | 409 | AbuseZero is checking the workspace's billing. | Try again in a minute, or contact support if the message says so. |  |
| `CURRENCY_CHANGE_FAILED` | 409 | The currency didn't change, and nothing else did. | Try again later. |  |
| `OWNERSHIP_TRANSFER_PENDING` | 409 | An ownership transfer is in progress. | Change the currency once it's finished. |  |
| `QUOTE_EXPIRED` | 409 | The [quote](https://docs.abusezero.com/docs/api-reference/billing#get-a-quote-for-a-plan-change) is older than 10 minutes, or no longer available. | Get a new quote. |  |
| `PLAN_UNCHANGED` | 409 | The change wouldn't change anything. | Read the [plan](https://docs.abusezero.com/docs/api-reference/billing#retrieve-the-plan) again. |  |
| `SUBSCRIPTION_INVOICE_UNPAID` | 409 | A renewal is unpaid, so the plan or the currency can't change. | [Pay the overdue invoice](https://docs.abusezero.com/docs/api-reference/billing#pay-an-overdue-invoice) first. |  |
| `BILLING_OPERATION_PENDING` | 409 | A payment for this request is still processing. | Retry with the same `Idempotency-Key` in a moment. |  |
| `PAUSE_SWAP_STALE` | 409 | A benefit or member you chose to keep active or pause changed. | Read the plan again and choose again. |  |
| `IMPORT_ROW_STATE` | 409 | The [row](https://docs.abusezero.com/docs/api-reference/imports#fix-a-row) doesn't need attention, so it can't be fixed. | List the import's problems and fix a row in `attention`. |  |
| `OWNER_CANNOT_LEAVE` | 409 | The workspace owner tried to [leave](https://docs.abusezero.com/docs/api-reference/workspace-settings#leave-the-workspace). | Transfer ownership or delete the workspace in the dashboard. |  |
| `BILLING_SWITCHING` | 409 | The workspace's billing details are still updating. | Wait a moment, then retry with the same `Idempotency-Key`. This error is retryable. |  |
| `SUBSCRIPTION_ENDING` | 409 | The subscription is set to end, so its plan can't change. | The workspace owner can keep the subscription in Workspace settings → Subscription, then change plans. |  |
| `SUBSCRIPTION_PENDING` | 409 | A previous subscription payment is still open. | Pay it in Workspace settings → Billing, under Invoices, or try again after it closes. |  |

## Rate limit

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `RATE_LIMITED` | 429 | The request went over a traffic limit. | Wait for the number of seconds in `Retry-After`, then retry with the same `Idempotency-Key`. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#rate_limited-429) |
| `IMPORT_HELD_LIMIT` | 429 | The workspace has as many [imports](https://docs.abusezero.com/docs/api-reference/imports) open or waiting for review as it can. | Confirm or discard an import, then start the new one. |  |
| `APPROVALS_WAITING_LIMIT` | 429 | 10 [approval requests](https://docs.abusezero.com/docs/api-reference/approval-requests) already wait in this workspace, or 5 from its machine clients. This error is retryable. | Ask the owner or an admin to review them, then try again. |  |
| `CURRENCY_CHANGE_LIMIT` | 429 | The workspace changed its [currency](https://docs.abusezero.com/docs/api-reference/billing#change-the-currency) several times today. | Try again tomorrow. |  |
| `CODE_ATTEMPTS_EXCEEDED` | 429 | Too many custom plan codes were tried in the last hour. | Try again in an hour. |  |
| `EXPORT_LIMIT` | 429 | The workspace, or you, requested as many [workspace data exports](https://docs.abusezero.com/docs/api-reference/workspace-exports) as the limits allow. | Try again at the time the message gives. |  |

Test events have their own limit of 10 per [webhook endpoint](https://docs.abusezero.com/docs/api-reference/webhook-endpoints#send-a-test-event) an hour, and [resends](https://docs.abusezero.com/docs/api-reference/webhook-deliveries#resend-a-webhook-delivery) a limit of 60 per endpoint an hour. Both are also returned as `RATE_LIMITED`.

## Unavailable

| Code | Status | Meaning | What to do | Fix guide |
|---|---|---|---|---|
| `TEMPORARILY_UNAVAILABLE` | 503 | AbuseZero couldn't finish the request. | Retry with the same `Idempotency-Key`. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#temporarily_unavailable-503-deadline_exceeded-504-or-evaluation_pending-409) |
| `LIMIT_CONFIGURATION_UNAVAILABLE` | 503 | AbuseZero couldn't confirm the workspace's traffic limits. | Retry shortly. |  |
| `DEADLINE_EXCEEDED` | 504 | The request reached its time limit. | Retry with the same `Idempotency-Key`. If the first attempt finished, you get its result. | [Troubleshooting](https://docs.abusezero.com/docs/troubleshooting#temporarily_unavailable-503-deadline_exceeded-504-or-evaluation_pending-409) |

## Skip reasons

A skipped evaluation isn't an error: `POST /v1/evaluations` returns `200` with `"status": "skipped"` and a `reason`, and no result was decided. Handle it as its own branch, and treat a reason you don't recognize like any other skip. See [Skipped evaluations](https://docs.abusezero.com/docs/api-reference/evaluations#skipped-evaluations).

| Reason | What to do |
|---|---|
| `insufficient_credits` | The workspace owner adds credits in **Workspace settings → Usage** or changes plan in **Workspace settings → Subscription**. |
| `billing_overdue` | The workspace owner settles the overdue payment in **Workspace settings → Billing**. |
| `benefit_paused` | The workspace is over its plan's limits. The owner reduces usage or changes plan. |
| `usage_limit_reached` | The workspace has reached its usage limit. Contact support@abusezero.com to raise it. |
| `service_inactive` | The workspace can't run evaluations right now. The workspace owner contacts AbuseZero support with the workspace ID (`74999074913993548694`). |

## Browser data statuses

An evaluation's `browser_data` says what reached it from the AbuseZero browser SDK. The evaluation runs in every case, with everything else it received. See [Browser data statuses](https://docs.abusezero.com/docs/concepts/browser-protection#browser-data-statuses).

| Status | What it means | Fix |
|---|---|---|
| `collected` | Browser data reached the evaluation. | Nothing to fix. |
| `not_passed_on` | The browser collected data for this claim, but your server didn't send its device token. | Pass `deviceToken` through to `identifiers.device_token`. |
| `site_not_listed` | The page isn't in your site list. | Add the site in **Developers → Browser SDK**. Only HTTPS sites are accepted. |
| `sdk_outdated` | The page runs a browser SDK version that's no longer supported. | Update the `abusezero` package or the standalone script address. |
| `expired` | The device token reached the evaluation too late. | Send the token in the evaluation soon after the browser returns it. |
| `not_loaded` | The script didn't load on the page, because your consent tool kept it from loading or the browser couldn't fetch it, and you reported it. | Nothing to fix. |
| `consent_declined` | The visitor declined consent. | Nothing to fix. |
| `blocked`, `timed_out`, `failed` | The browser couldn't complete collection, for example because of a blocker or a poor connection. | Nothing to fix for a single evaluation. If it happens often, check the **Browser data** tab of **Developers → Browser SDK**. |

## Webhook delivery errors

A delivery attempt that didn't get a `2xx` reply records one of these. See [Delivery errors](https://docs.abusezero.com/docs/api-reference/webhook-deliveries#delivery-errors).

| Error | Meaning | Counts toward the daily limit |
|---|---|---|
| `timeout` | The endpoint didn't reply within 10 seconds. | Yes |
| `connection_failed` | The connection was refused, reset or never accepted. | Yes |
| `tls_failed` | The endpoint's certificate isn't valid for its host name, or can't be trusted. | Yes |
| `domain_not_found` | The host name doesn't exist. | Yes |
| `address_blocked` | The host name points to an address that isn't on the public internet. AbuseZero sends only to public addresses. | No |
| `lookup_failed` | AbuseZero couldn't look up the host name. An event delivery is retried. | No |
| `internal_error` | The attempt failed inside AbuseZero. An event delivery is retried. | No |
| `feature_unavailable` | Webhook delivery is unavailable for this workspace. This delivery is not retried automatically when delivery resumes. | No |
| `endpoint_disabled` | The endpoint was disabled before the delivery was sent. | No |
| `daily_limit` | The workspace reached its [daily delivery limit](https://docs.abusezero.com/docs/concepts/webhooks#deliveries-and-limits). The delivery isn't retried. | No |
