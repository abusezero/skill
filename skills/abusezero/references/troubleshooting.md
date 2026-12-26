# Troubleshooting

Each entry gives the symptom, the calls that check it, and the fix. Every error code, with its meaning and what to do, is in `references/tables/errors.md`; every reason code in `references/tables/reasons.md`. Center every fix on what the product controls: the inputs it sends, its keys, its setup and its policy.

## First, for any failure

1. Read `error.code`, `error.retryable`, `error.field` and `request_id`. Never parse `error.message`.
2. `retryable: true`: retry the same request with the same idempotency key, after `Retry-After` when there is one.
3. Look the code up in `references/tables/errors.md`. Its "What to do" column is the fix.
4. For an evaluation request, find it in the request logs by its `request_id`: `GET /v1/request-logs/{id}`.
5. Still stuck: `references/playbooks/contact-support.md`, with the `request_id`.

## Signing in and access

**`npx abusezero@latest whoami` says not signed in.** Run `npx abusezero@latest login`, or `setup` for a person without an account. On a machine without a browser, add `--device`.

**`INVALID_ACCESS_TOKEN` (401).** The sign-in ended: a year without use, a disconnect, a password reset, a sign-out everywhere, or removal from the workspace. Sign in again. If the value was meant to be an API key, check that it was copied in full.

**`INVALID_API_KEY` or `API_KEY_EXPIRED` (401).** Check the env variable holds the complete current key (`sk_…` or `rk_…`). A revoked or expired key is replaced, not extended: `references/playbooks/rotate-keys.md`.

**`KEY_TYPE_NOT_ALLOWED` (403).** A publishable key reached a server endpoint, or a server key the browser. Use a secret or restricted key on the server and the publishable key on pages.

**`KEY_PERMISSION_DENIED` (403).** The key lacks the scope named in the message. For `operations:management`, no key works: use your sign-in.

**`OAUTH_SCOPE_REQUIRED` (403).** Your sign-in lacks the scope: `references/playbooks/ask-for-more-access.md`.

**`PERMISSION_REQUIRED` (403).** The member you act for lacks the permission. Check with `GET /v1/me`, then ask the workspace owner or an admin.

**`WORKSPACE_REQUIRED` or `WORKSPACE_ACCESS_DENIED` (403).** OAuth requests name a workspace in `AbuseZero-Workspace`, from `GET /v1/workspaces`. With the CLI: `npx abusezero@latest workspaces use <workspace_id>`. On the MCP server: `abusezero_list_workspaces`, then `abusezero_select_workspace`. `WORKSPACE_ACCESS_DENIED` also means the member is suspended in that workspace: contact its owner.

**`ONBOARDING_REQUIRED` (403).** The workspace isn't created yet: it's created when its first payment goes through or a custom plan code is redeemed. Finish the onboarding session, or have the owner finish it.

**`WORKSPACE_SUSPENDED` (403).** Every request is refused, reads included. Retrying doesn't help. Contact support with the `request_id`.

## Evaluation requests

**`BENEFIT_NOT_FOUND` (404).** `benefit` is the benefit's key, such as `pro_trial`, not its ID. Check with `npx abusezero@latest benefits list --output table`.

**`INVALID_FIELD`, `UNSUPPORTED_FIELD` or `MALFORMED_JSON`.** `error.field` names the field. `UNSUPPORTED_FIELD` is a field the action doesn't define, on every endpoint and MCP tool, and `INVALID_FIELD` a value it can't take. Compare the request with the evaluation fields in `references/concepts/evaluations.md`. A custom identifier must be registered, with its key version, before it's sent. `MALFORMED_JSON` means the body isn't JSON, or `Content-Type: application/json` is missing.

**`IP_NOT_ROUTABLE` (422).** `context.ip` is a private, loopback or documentation address, often the server's own or a load balancer's. Send the visitor's public IP from the trusted proxy's forwarded headers, or leave it out.

**`IDEMPOTENCY_KEY_REQUIRED` (422).** Every write sends `Idempotency-Key`: 1 to 128 printable characters with no spaces. A key that's sent but isn't valid returns `INVALID_FIELD`, with `field` set to `idempotency_key`.

**`IDEMPOTENCY_CONFLICT` (409).** The same key went with a different body. A retry sends the original body; a new request uses a new key. This is a bug in the product's code: fix where the key is made.

**`CLAIM_CONFLICT` (409).** The claim ID belongs to a different user. Use one claim ID per award.

**`CLAIM_PERIOD_ENDED` (409).** The benefit's eligibility resets by period, and this claim ID belongs to an earlier one. Use a new claim ID for the new period.

**`DEVICE_TOKEN_INVALID`, `DEVICE_TOKEN_SCOPE`, `DEVICE_TOKEN_USED` or `BROWSER_SDK_UPGRADE_REQUIRED`.** Send `deviceToken` from `observe()` unchanged, collected for the same `claim_id`, once per claim, from a current browser SDK.

## Skipped evaluations

**Evaluations return `"status": "skipped"`.** Nothing was decided. Match the reason in the skip reason table of `references/tables/errors.md`, then `references/playbooks/low-credits-and-failed-payments.md`. Read the account status to confirm the cause.

## Results

**A real user was denied.**
1. Read the evaluation's `reason`, then its meaning in `references/tables/reasons.md`.
2. Check the policy version it ran under: a recent policy change may have decided it.
3. Check `inputs`: a missing input changes what AbuseZero can see.
4. For a prior-claim reason, read the association graph (`GET /v1/evaluations/{id}/graph`) to see the earlier outcomes behind it.
5. To let this person through from now on, add an allow list entry. If the product delivered the benefit anyway, record a grant after a deny.
6. To change how the benefit treats claims like this, adjust its protection level, its custom policy or, for `automation`, its Automation and AI agents option. Test against past traffic first.
7. If the earlier claim was never actually granted, report its outcome as `not_granted` so it stops counting.

**`previously_authorized` on a repeat claim.** The same claim ID was evaluated again after it was allowed, or after a grant after a deny. Nothing to fix for a retry; a new award needs a new claim ID.

**Every claim is allowed.** Check the benefit's `protection_mode`: `observe` allows every claim and records `observed_result`. Check for a broad allow list entry. Check that the benefit's policy is the one intended.

**Repeat claims aren't recognized.** Check what the evaluations receive: `inputs` shows each identifier `received` or `missing`. Send `subject.external_id`, the device token, the visitor's public IP and the payment fingerprint when the product has them. Check that outcomes aren't reported `not_granted` for benefits that were granted, that claim history from before AbuseZero is imported, and that each award has its own `claim_id`.

**The share of denials changed suddenly.** Check the product's side first: a new policy or version, a changed benefit setting, a new claim path, or a change in the identifiers the code sends. Compare evaluations from before and after with their `policy.version` and `inputs`.

## Browser data

**`inputs.device: missing` or `browser_data: not_sent`.** The evaluation had no `identifiers.device_token`. Pass `deviceToken` from `observe()` to the server and send it unchanged, whatever its status.

**Another `browser_data` status.** Each status and its fix is in the browser data status table of `references/tables/errors.md`. The evaluation still ran in every case.

**Browser collection shows `script_missing`.** AbuseZero hasn't heard from the browser SDK recently while evaluations arrive. Check that `init` runs on every page leading to a claim, with the publishable key; that the page is in the site list; and that the Content Security Policy includes the sources under **Content Security Policy** in **Developers → Browser SDK → Script → View install code**.

## Outcomes

**Reporting fails with `OUTCOME_CONFLICT` (409).** The message says why: the outcome can't move to that state, a newer evaluation replaced this one, the claim's approval expired, or the external outcome ID belongs to another claim. Read the claim's evaluations (`GET /v1/evaluations` with its `claim_id` as `query`) and report against the current one with a change its state accepts.

**An evaluation fails with `OUTCOME_CONFLICT` (409).** The benefit reports outcomes, and an earlier evaluation of this claim passed its `due_at` without a report. Report that outcome first, then evaluate again.

**`REASON_REQUIRED` (422).** `not_granted`, `reversed` and a grant after a deny each need a `reason` of 3 to 500 characters.

**Outcomes stay `awaiting_outcome` or become `outcome_unknown`.** The product isn't reporting. Find the code path that should report, using the AGENTS.md note, and fix it.

## Webhooks

**`WebhookVerificationError`, or a hand-written check fails.** Verify the raw body before any parsing, with this endpoint's own secret. After a rotation, accept both secrets for 24 hours. "Too old" means the server's clock is off.

**Deliveries show `timeout`.** The endpoint didn't reply within 10 seconds. Reply `2xx` first, then process from a queue.

**`connection_failed`, `tls_failed` or `domain_not_found`.** The host name must exist and accept HTTPS from the public internet with a valid certificate for that name. Verify each request by its signature.

**`address_blocked`.** The host name points to a non-public address. Use a public host name.

**The endpoint shows `disabled_reason: "failures"`.** Every counted delivery failed for days. Fix the cause shown in the delivery log, send a test event (it reaches disabled endpoints), then enable the endpoint. Resend the `not_sent` deliveries you need.

**`disabled_reason: "benefits_deleted"`.** Every benefit the endpoint was limited to was deleted. Choose new benefits, then enable it.

**`not_sent` with `daily_limit`.** The workspace reached its daily delivery limit. Find the endpoint receiving more than expected, or failing and being retried, and fix it. Counting starts again at 00:00 UTC; resend what you need.

**The same event arrives twice.** Delivery is at least once. Skip `id`s already handled.

## Imports

**The import is `failed`.** `failure.code` says what to fix: `csv_columns` (column names), `row_limit` (too many or no rows), `file_too_large` (split the file), `file_not_uploaded` (upload again), `csv_unreadable`, `file_changed` or `import_failed` (import again).

**Rows need attention.** List them with `GET /v1/imports/{id}/problems`; each kind says what's wrong. Fix the source, then import those rows again.

**`IMPORT_HELD_LIMIT` (429).** Too many imports are open or waiting for review. Confirm or discard one first.

**`IMPORT_EXPIRED` (410).** Nobody confirmed it in time. Import the rows again.

## Deletions and exports

**`DELETION_IN_PROGRESS` or `IMPORTS_IN_PROGRESS` (409).** Wait for the running deletion or the adding import, then retry.

**An export is `failed` with `too_many_rows`.** Request fewer days.

**`EXPORT_NOT_READY` (409).** Wait until its `state` is `complete`.

## Approval requests

**An approval request stays `waiting`, or a payment stays `requires_action`.** Nobody has decided yet, or the payment method was declined and the owner hasn't chosen another one. Give the person the link again, and check that they have the right role: `references/concepts/approval-requests.md` says who approves what.

**`APPROVAL_REQUEST_NOT_FOUND` (404).** Another connection made the request, or the ID is wrong. Read it with the same machine client or sign-in that asked.

**`APPROVALS_WAITING_LIMIT` (429).** Too many requests wait in the workspace. Have the owner or an admin review them, then retry.

**`EXPORT_APPROVAL_REQUIRED` (403).** This connection didn't ask for that workspace data export, or nobody approved it. Request a new one and give the person the link.

**A machine client's secret is missing from the result.** It's returned only the first time the approved request is read. Ask to rotate the secret, and read the new request once it's approved.

## The AbuseZero CLI and MCP server

**A CLI command exits with code 3.** The sign-in ended: sign in again. Code 4 is permission denied; 5 not found; 6 conflict; 7 temporarily unavailable, so retry with the same `--idempotency-key`. When the sign-in service is down or rate-limited, the CLI exits 7 and keeps the sign-in.

**A permanent CLI command fails in a script.** Add `--yes`.

**MCP tools are missing.** A connection sees only the tools its scopes allow, and a connection made with an API key never sees `operations:management` tools. Reconnect with OAuth, or ask for more access.

**MCP calls return `WORKSPACE_REQUIRED`.** The sign-in can reach more than one workspace, or none. Call `abusezero_list_workspaces`, then `abusezero_select_workspace`: the choice is remembered for the connection. With no workspace, start one with `abusezero_start_onboarding`. API keys and machine clients always use their own workspace.

**The local MCP server returns `SIGN_IN_REQUIRED`.** Run `abusezero login`. The server picks up the sign-in without a restart; if the tools don't appear, reload the server in the app. `TEMPORARILY_UNAVAILABLE` means try again shortly.

**An MCP call returns `RATE_LIMITED`.** Its text says how long to wait, and `structuredContent.error.retry_after_seconds` gives the seconds. Retry with the same `idempotency_key`.

## Limits and availability

**`RATE_LIMITED` (429).** Wait for `Retry-After`, then retry with the same key. Limits depend on the plan; read them from the account status. Dry-run evaluations have their own limit, and so do replays and simulations.

**`TEMPORARILY_UNAVAILABLE` (503), `DEADLINE_EXCEEDED` (504) or `EVALUATION_PENDING` (409).** Retryable. Retry with the same key: if the first attempt finished, the original result comes back. Check service status with `GET https://api.abusezero.com/v1/public/status`.

## The skill itself

**`skill install` says a file failed its check.** A download didn't match the manifest's digest, so nothing was written. Run the command again. If it keeps failing, check the network for a proxy that rewrites responses.

**`skill install` says it skipped a folder.** That `abusezero` folder links to a folder that has other files in it, or to a file, so the command left it alone. Any folder it doesn't name was still installed. Ask the person before you remove the link, then run the command again. Use `--global` only when the message suggests it and the person agrees, because it installs the skill for the whole machine.

**`skill install` says it left AGENTS.md as it is.** The project's AGENTS.md links to a file outside the project, so the command didn't add the AbuseZero section, or a pointer to it in CLAUDE.md or the other instruction files. The skill itself is installed. To keep the section in this project, ask the person whether to replace the link with a file of its own, then run the command again. The command also leaves CLAUDE.md or another instruction file as it is when that file links outside the project.

**A CLI command says the skill is out of date.** Run `npx abusezero@latest skill install`, then read SKILL.md again.
