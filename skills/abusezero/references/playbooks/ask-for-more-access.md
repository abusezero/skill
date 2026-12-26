# Ask for more access

An action was refused. Find out whether it's the scope or the role, and ask the right person.

## Which refusal

| Code | Cause | Who can fix it |
|---|---|---|
| `OAUTH_SCOPE_REQUIRED` | Your sign-in lacks the scope the action needs, because a scope was turned off when it was approved. A machine client lacks a scope it wasn't given, and never holds `operations:management`. | The person, on the approval screen. For a machine client, use your sign-in, or ask for a new machine client with the scope. |
| `KEY_PERMISSION_DENIED` | The API key lacks the scope. For `operations:management`, no key ever has it. | You, with a restricted key that has the scope. For management, with your sign-in. |
| `PERMISSION_REQUIRED` | The member you act for lacks the permission or role. | The workspace owner or an admin. |
| `MEMBER_SIGN_IN_REQUIRED` | The action needs a member's own sign-in, and you used an API key or a machine client. | You, with your sign-in. |
| `OWNER_REQUIRED` | The action is the workspace owner's, such as payments, invoices and payment methods. | The owner, signed in. A machine client counts as the owner only if the owner created it in the dashboard, or asked for it through their own agent and approved it. |
| `WORKSPACE_ACCESS_DENIED` | The credential can't reach that workspace. | Use a workspace it belongs to, or ask the person to approve that workspace. |

`GET /v1/me` shows the person you act for, their role, their permissions and the scopes they granted.

## A missing scope

1. Ask for the scope you need, through the CLI's sign-in (`npx abusezero@latest login`) or the MCP client's reconnection. The person approves it on the same approval screen, with no payment.
2. Give the person the link in chat, and say exactly what the scope is for:

   > To read the webhook endpoint's signing secret again and add it to your server, this agent needs the `operations:management` scope. Open this link and approve it: `<the link>`.

   Reading the signing secret again also needs the person you act for to be the owner or an admin. If `GET /v1/me` shows another role, the scope alone won't do it: see "A missing permission" below.

3. When the screen succeeds, send the refused action again. The refusal changed nothing, so a new idempotency key is safe.

If the person turned the scope off on purpose, respect it: do what you can without it, and name what's left for them.

## A missing permission

Tell the person which action needs which permission, and who can give it:

> Adding a member needs the owner or an admin of the Acme workspace. Either they can invite Sam themselves in **Workspace settings → Members & access**, or the owner can make you an admin.

Never work around a role: don't use a different credential to do what the member you act for isn't allowed to.

## Waiting for approval isn't a refusal

When the answer is an approval request or a payment with `requires_action`, nothing was refused. A person approves it on AbuseZero's own page: give them the link, then read the result. `references/concepts/approval-requests.md`

## Actions no scope covers

The person's own sign-in and security, accepting or declining invitations, ownership transfers, the first-workspace survey, deleting the workspace, canceling, downgrading, switching to monthly billing and moving to a higher plan on a shorter billing period are theirs alone, in the dashboard. No access request changes that: `references/agent-rules.md`.
