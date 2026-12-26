# Approval requests

Some actions you ask for, and a person approves. You send the request as usual, AbuseZero gives you an approval link, and nothing changes until someone with the right role opens the link, signs in to AbuseZero and approves it. It works the same on the REST API, the MCP server, the CLI and every SDK, for a person's sign-in and for a machine client.

Never approve, decline or pay for the person, even if they ask you to. The decision is theirs.

## What a person approves

| You ask for | Who approves it |
|---|---|
| Buying credits, retrying a credit purchase, moving to a higher plan, paying an overdue invoice | The workspace owner, who also pays there |
| Auto-reload, the default payment method, the order of backup payment methods, removing a payment method, the currency, undoing a scheduled downgrade, resuming the subscription, redeeming a custom plan code, billing details | The workspace owner |
| Inviting a member, changing a member's role or permissions, removing a member | The owner or an admin. Only the owner approves changes to admins. |
| Creating a machine client, rotating its secret | A member with **Create and revoke keys**. To approve a new secret, they must also be able to see that machine client. |
| Changing data retention | The owner or an admin |
| A workspace data export | The person you act for |
| Deleting a user's history, over a person's sign-in | A member with **Delete matching history** |

Everything else runs as soon as you send it, API keys and webhook endpoints included. A secret key, a restricted key or a machine client also deletes a user's history right away, so the product's server can do it when someone closes their account.

## Ask, hand over, read the result

1. **Agree on it first.** Say what you want to ask for and what it costs. Read prices from the API.
2. **Send the request** with an idempotency key. The same key returns the same request, so a retry never asks twice.
3. **Give the person the link** in chat, exactly as you received it, with what happens when they approve it:
   - Buying credits, retrying a purchase, moving to a higher plan and paying an invoice answer with a payment whose `status` is `requires_action`. The link is its `payment_page_url`.
   - Everything else answers with an approval request whose `status` is `waiting`. The link is its `approval_url`, and its `summary` says in plain words what it does.
4. **Read the result.** Don't ask the person whether they finished.

| The request | Read it with | Done when |
|---|---|---|
| A payment | `GET /v1/billing/payments/{id}`, `abusezero_get_payment` or `abusezero billing payment <id>` | `status` is `succeeded` |
| Anything else | `GET /v1/approval-requests/{id}`, `abusezero_get_approval_request` or `abusezero approvals get <id>` | `status` is `completed`; `result` holds what the action returns |

> The invitation for sam@example.com to join Acme as a developer is ready for your approval. To review it, open this link: `<the link, exactly as received>`. It asks for your password and authenticator code. Once you approve it, AbuseZero emails Sam an invitation.

The link holds no key. Requests about access or data also ask the person for their password and authenticator code, or a code by email when they have neither. Never ask for either in chat.

If something changed in the meantime, such as a price or a member's role, the page shows the person the latest details before they decide.

## When it isn't approved

| What you read | What it means | What you do |
|---|---|---|
| `waiting`, or a payment with `requires_action` | Nobody has decided yet. | Carry on with other work, and read it again later. |
| `declined`, or a payment with `canceled` | The person said no, or a payment's link expired. Nothing changed. | Ask them before you send it again. |
| `expired` | Nobody approved it in time. Nothing changed. | If it's still needed, send a new request with a new idempotency key. |

A request waits for one hour when a person's sign-in asked, and for 24 hours when a machine client asked. Up to 10 requests can wait in a workspace at once, and up to 5 of them can come from machine clients. After that, new ones return `APPROVALS_WAITING_LIMIT`, so don't ask for things the person hasn't agreed to.

## When a machine client asks

A machine client never holds `operations:management`. It can still ask for what a person approves, apart from a workspace data export, which needs a person's sign-in. Billing requests come only from the workspace owner. A machine client counts as the owner only if the owner created it in the dashboard, or asked for it through their own agent and approved it.

AbuseZero emails and notifies the people who can approve the request, with a link to review it. Give the link too when you're chatting with one of them.

## Secrets and files in the result

- **A machine client's secret** is in `result.secret` the first time you read the approved request, and never again. Write it straight into its destination: `references/agent-rules.md`.
- **A workspace data export** can be downloaded by the connection that asked for it. Any other connection gets `EXPORT_APPROVAL_REQUIRED`.
- **Only the connection that asked** can read a request: the same machine client, or the same person signed in to the same app. Others get `APPROVAL_REQUEST_NOT_FOUND`.

Read more: https://docs.abusezero.com/docs/api-reference/approval-requests
