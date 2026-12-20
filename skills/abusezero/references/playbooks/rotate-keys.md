# Rotate keys and secrets

Replace a credential when it may have leaked, before it expires, or when someone who knew it leaves. Rolling and revoking API keys, and showing or rotating webhook signing secrets, need `operations:management`, which only a person's sign-in holds, so use yours. Revoking a machine client needs your sign-in too. Rotating a machine client's secret is something you ask for, and a member with **Create and revoke keys** approves: `references/concepts/approval-requests.md`. Listing keys and reading request and audit logs need only `operations:general`.

## A secret or restricted key, without downtime

1. **List the keys** and find the one in use: its name, type, scopes, last use and expiry. The secret itself is never shown again.
2. **Roll it.** Rolling creates a new key with the same name, type, scopes and lifetime, and keeps the old key working for a period you choose: 1 hour, 24 hours or 7 days. The new secret comes back once: write it straight into the env file and the host's secret settings.
3. **Deploy** the new secret everywhere the old one runs.
4. **Confirm** the new key is used: the key list's last use moves to the new key, and the old one's stops.
5. **Let the old key lapse**, or revoke it at once when it leaked.

A leaked key: roll it with the shortest overlap, deploy, then revoke the old key straight away. Then read the request logs and audit logs for activity you don't recognize, and tell the person what you found.

The workspace owner and admins are emailed when a key is rolled, revoked, about to expire or still in use after it stopped working. The key's creator is too, while still a member.

## Expiring keys

A key's expiry can't be extended. Before it expires, create a replacement or roll it, deploy it, and let the old one expire. Requests with an expired key fail with `API_KEY_EXPIRED`; with a revoked one, `INVALID_API_KEY`.

## The publishable key

It doesn't expire, and it can't be rolled or revoked. It only sends browser data, so a copy in page source isn't a leak.

## A machine client's secret

Ask for the rotation and give the person the approval link. The moment they approve it, the old secret and every token issued with it stop working. Read the approved request at once: the new secret is in `result.secret` that one time. Write it straight into its destination and deploy it. Choose a time when the jobs that use it can wait.

To change a machine client's scopes, ask for a new one, deploy it, then revoke the old one.

## A webhook signing secret

After a rotation, requests are signed with both secrets for 24 hours. Deploy the new one beside the old one, then remove the old one: `references/playbooks/receive-webhooks.md#rotate-the-signing-secret`.

## When someone leaves the team

Their OAuth sign-ins stop working for the workspace at once. Keys and machine clients belong to the workspace and keep working. Rotate every secret they could read: keys in shared env files, machine client secrets in CI, webhook signing secrets.

## Record it

Update the AGENTS.md note if a variable name changed. Never write the new value anywhere but its destination.

Read more: https://docs.abusezero.com/docs/keys-and-access#secret-and-restricted-keys
