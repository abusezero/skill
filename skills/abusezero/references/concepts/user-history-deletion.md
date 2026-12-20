# User-history deletion and exports

## Deleting one user's history

Deleting a user's history removes their claims and outcomes from the workspace. Afterwards, the user can qualify for the benefits again. Shared devices and networks that other users also used are kept.

Because export files and uploaded import files can hold the user's data, a deletion also removes every finished export file and uploaded import file in the workspace. The user's rows leave every import that's waiting for review, so they're never added later, and an import whose rows are still being checked ends as `failed`.

Deletions are permanent and can't be reversed. They run in the background and report their progress.

### The selector

Identify the user the way the evaluations did:

| The evaluations sent | Selector |
|---|---|
| `subject.external_id` | `{ "kind": "subject", "user": "<that ID>", "email": false }` |
| Only an email address | `{ "kind": "subject", "user": "<the address>", "email": true }` |

### The steps

1. **Dry-run the deletion.** `POST /v1/data-deletions/dry-run` with the selector returns `counts`, including `files`, the export and import files it would remove. Nothing is deleted.
2. **Request the deletion** with the same selector: `POST /v1/data-deletions`. It needs an idempotency key.
3. **Read its status** at `status_url` (`GET /v1/data-deletions/{id}`) while `state` is `pending`. Stop polling when it is `complete` or `blocked`. If it is `blocked`, contact support for help. While it runs, new claims for that user return `DELETION_IN_PROGRESS`.

A deletion can't start while an import is adding rows (`IMPORTS_IN_PROGRESS`) or while the same user's history is already being deleted (`DELETION_IN_PROGRESS`). Trying to delete a whole workspace this way returns `WORKSPACE_DELETION_EXCLUDED`: the owner deletes a workspace in the dashboard.

### Who can run it

All three steps need `operations:general`, so the product's own backend can run them with its server key when its users close their accounts. Over a person's sign-in, the member also needs the permission to delete matching history, and the deletion waits until a person approves it: `references/concepts/approval-requests.md`. `data_deletion.completed` is sent to webhook endpoints when a deletion finishes.

## Evaluation exports

An evaluation export is a CSV of the workspace's evaluations over a number of days back. Request it with `POST /v1/exports`, read it at `GET /v1/exports/{id}` until `state` is `complete` or `failed`, then get a short-lived download address with `GET /v1/exports/{id}/download` and fetch the file straight away. `include_evidence: true` adds each signal family's assessment. An export holds a limited number of evaluations; when the range holds more, it fails with `too_many_rows`, so request fewer days. Over a person's sign-in, exports need the member permission to export data, and exports with evidence also need the permission to reveal personal identifiers.

## Workspace data exports

A workspace data export is a different thing: everything the requester can see in the workspace, as password-protected ZIP files. An agent may request one and sets the ZIP password, which is reusable, not one-time. Request `encryption: "aes256"` unless the person needs the tools built into Windows or macOS to open the files. Store the password like an API key, in the env file or the person's secret store, never in chat, and tell the person where it is. The export starts once the person you act for approves it (`references/concepts/approval-requests.md`), and you can then download it with the same connection. An API key or a machine client can't request one, because an export holds only what its requester can see.

Read more: https://docs.abusezero.com/docs/guides/export-and-delete-data
