# Delete a user's history when they close their account

When one of the product's users closes their account, or asks to be forgotten, delete their history from AbuseZero. The product's backend can do it on its own, with its server key: deleting a user's history needs only `operations:general`. Read `references/concepts/user-history-deletion.md` first.

Deletions are permanent. Run the dry run first, every time.

## 1. Build the selector the way the evaluations did

| The evaluations sent | Selector |
|---|---|
| `subject.external_id`, with or without an email | `{ "kind": "subject", "user": "<that ID>", "email": false }` |
| Only an email address | `{ "kind": "subject", "user": "<the address>", "email": true }` |

The request sends it as `selector`. Other selector kinds are in https://docs.abusezero.com/docs/api-reference/data-deletions#the-selector.

## 2. Dry-run the deletion

```ts
const dryRun = await abusezero.dryRunDataDeletion({
  selector: { kind: "subject", user: "user_4821", email: false },
});
```

Check `counts`. `files` is the number of finished export files and uploaded import files the deletion would also remove from the workspace, because those can hold the user's data.

## 3. Request the deletion

```ts
const deletion = await abusezero.requestDataDeletion({
  selector: { kind: "subject", user: "user_4821", email: false },
}, "delete-user-4821");
```

With the CLI, `abusezero data-deletions create --selector '<the selector>' --idempotency-key delete-user-4821` asks you to confirm, because the deletion is permanent. In a non-interactive run, add `--yes`. A server key or a machine client starts the deletion right away. With your sign-in, the answer is an approval request: give the person its `approval_url`, and read the deletion from its `result` once it's `completed` (`references/concepts/approval-requests.md`).

- `IMPORTS_IN_PROGRESS`: an import is adding rows. Retry when it's `added`.
- `DELETION_IN_PROGRESS`: this user's history is already being deleted.

## 4. Read its status

Read `status_url` (`GET /v1/data-deletions/{id}`) while `state` is `pending`. Stop polling when it is `complete` or `blocked`. If it is `blocked`, contact support for help. While it runs, new claims for the user return `DELETION_IN_PROGRESS`. `data_deletion.completed` is also sent to webhook endpoints.

## 5. Wire it into the product

Most products call this from their own account-deletion flow:

```ts title="server/close-account.ts"
import { abusezero } from "../lib/abusezero";

export async function closeAccount(userId: string) {
  // ...the product's own account deletion...
  await abusezero.requestDataDeletion({ selector: { kind: "subject", user: userId, email: false } }, `delete-${userId}`);
}
```

Store the deletion's ID, and have a job read its status while it is pending. Stop polling when it is complete or blocked. If it is blocked, contact support for help. The idempotency key ties the request to the user, so a retried account closure never requests twice.

## What this doesn't do

- It doesn't delete a workspace: the owner does that in the dashboard.
- After deletion, the user can qualify for the benefits again. If the person wants a returning user kept out, that's a block list entry, which is a separate decision with its own reason.

Read more: https://docs.abusezero.com/docs/guides/export-and-delete-data#delete-a-users-history
