# Claim history imports

Claim history is the record of benefits a workspace has already granted. Importing the benefits the product granted before AbuseZero means protection starts with the full history on day one: a user who took the trial last year is recognized on their first claim through AbuseZero.

## How every import works

The same path, from code, from a CSV file or from the dashboard:

1. AbuseZero checks every row in the background.
2. The import waits as `ready_to_review`. **Nothing is added until it's confirmed.**
3. Confirming adds the ready rows and skips rows that need attention. Discarding adds nothing.
4. The import moves to `adding`, then `added`.

- An import never changes a claim or outcome that already exists, and importing the same claim again doesn't add it twice.
- A held import expires after a set number of days if nobody confirms it (`IMPORT_EXPIRED`). Read the current period on https://docs.abusezero.com/docs/guides/import-claim-history.
- A workspace can hold a limited number of open imports at once (`IMPORT_HELD_LIMIT`): confirm or discard one before starting another.
- An import from code can send `confirm: true` to add its ready rows as soon as checking ends.

## What a row holds

Each row is one benefit the product actually granted. In JSON rows:

| Field | Required | Meaning |
|---|---|---|
| `subject.email` | Yes | The user's email address. |
| `granted_on` (`YYYY-MM-DD`), with an optional `granted_time` | One of the two | The date it was granted, read in the request's `time_zone` or the workspace's. A date after today is a problem on its row. |
| `occurred_at` | One of the two | The exact moment, ISO 8601 with an offset. Never both. |
| `benefit` | Unless the request's `benefit` covers every row | The benefit's key. The benefit must exist. |
| `subject.external_id` | No, recommended | The product's user ID. |
| `claim_id` | No, recommended | The product's ID for the claim, the same one evaluations send. A later evaluation of the same claim recognizes it. |
| `identifiers.payment` | No | The payment method, with the same `provider`, `scope` and `fingerprint` the evaluations send. |

A CSV file uses the columns `email`, `benefit`, `granted_on`, `granted_time`, `occurred_at`, `user_id`, `claim_id` and `payment_fingerprint`, described in https://docs.abusezero.com/docs/api-reference/imports#file-format.

## Three ways to import

| Source | Path |
|---|---|
| A database the product's server can read | `POST /v1/imports` with up to 1,000 rows per request, each batch with its own idempotency key. Node.js SDK `importClaimHistory()`, CLI `abusezero imports create`, MCP `abusezero_import_claim_history`. |
| A CSV file from another system | `POST /v1/imports/csv` returns an upload address and headers; `PUT` the file there. The file has a size and row limit, given on the imports reference. |
| A spreadsheet in another layout, or XLSX, XLS or ODS | The person imports it in the dashboard (**Data import**), or you convert it to CSV first. The server never reads spreadsheets. |

## Reviewing problems

When `rows.attention` isn't zero, `GET /v1/imports/{id}/problems` lists each problem's row number, kind and field, never the value. Fix those rows in the source and import them again: discard and resend the corrected batch, or confirm this import and send the corrected rows in a new one.

## Scope

Importing, reading, confirming and discarding all need `operations:general`. Over a person's sign-in, the member also needs the permission to manage integrations, lists and imports.

`import.completed` is sent to webhook endpoints when an import is added.

Read more: https://docs.abusezero.com/docs/guides/import-claim-history and https://docs.abusezero.com/docs/api-reference/imports
