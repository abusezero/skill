# Scopes and credentials

Every request to AbuseZero carries one credential, and every credential reaches only the workspaces it was granted. No request parameter widens what a credential can reach.

## The three scopes

| Scope | Allows |
|---|---|
| `operations:general` | Reading anything in the workspace that isn't a secret, plus the day-to-day work: evaluations, evidence, outcomes, dry-run evaluations, simulations and replays, imports, evaluation exports, workspace data exports, user-history deletions, webhook tests and resends, notifications, support tickets, and reads of credits, usage, plan, limits and account status. |
| `operations:configuration` | How AbuseZero is set up: benefits, custom policies, allow and block lists, custom identifiers, the browser SDK site list, webhook endpoints, workspace settings, email notification settings and billing details. |
| `operations:management` | Keys, money, members and data retention: API keys, machine clients, authorized apps, webhook signing secrets, members and invitations, data retention, payment methods, auto-reload, buying credits, upgrades and custom plan codes. |

The scopes are independent; none includes another. A credential needs the one scope each action names: `references/tables/actions.md`. The browser SDK uses a separate scope, `observations:create`, through the publishable key alone.

## Credentials

| Credential | Looks like | Runs in | Scopes |
|---|---|---|---|
| Secret key (broad access) | `sk_…` | The product's server | `operations:general` and `operations:configuration`, in one workspace |
| Restricted key | `rk_…` | The product's server | `operations:general`, `operations:configuration` or both, as chosen; changeable later |
| Publishable key | `pk_…` | The product's pages | Browser data only |
| OAuth access token | Opaque | The AbuseZero CLI, MCP clients, OAuth apps and agent sign-ins | Any of the three, as the person approved, in the workspaces they can reach |
| Machine client | A client ID and secret | Scripts, CI and cloud agents, through the REST API, the CLI and the MCP server | `operations:general`, `operations:configuration` or both, as chosen, in the one workspace it belongs to |

- **No API key holds `operations:management`.** A request with an API key alone never reaches it, the MCP server connected with a key included. Use a person's OAuth sign-in, in the browser or with a device code.
- **OAuth acts for a person.** A sign-in has the person's role and permissions in each workspace. Scopes never replace member permissions, so a connection never does more than the member who approved it may do. Removing the person from the workspace ends the sign-in's access there.
- **No machine client holds `operations:management` either.** It can still ask for what a person approves, such as an invitation or a credit purchase: `references/concepts/approval-requests.md`.
- **Machine clients belong to the workspace.** They keep working when their creator leaves, changes role, resets a password or changes email, until revoked. Their scopes and name never change: to change them, create a new one, deploy it, then revoke the old one. Their scopes decide their access, without member permissions, with two exceptions. Actions that need a member's own sign-in, such as listing or revoking machine clients and authorized apps, resending or canceling an invitation, notifications and workspace data exports, return `MEMBER_SIGN_IN_REQUIRED`. The owner's billing actions, such as payments, invoices and payment methods, need the owner (`OWNER_REQUIRED`). A machine client counts as the owner only if the owner created it in the dashboard, or asked for it through their own agent and approved it. The actions table marks each one.
- **Agent sign-ins last.** An agent's OAuth sign-in renews every time it's used and ends after a year without use, or when it's disconnected, the person resets their password or signs out everywhere, or the person leaves the workspace.
- **Keys expire if set to.** A key's expiry is 1 to 3,650 days or none. Expiring keys email the workspace owner and admins beforehand. Rolling a key replaces it without downtime: the old key keeps working for a chosen period.
- **Secrets show once.** A new key's secret comes back once, in the response. A machine client's comes back once, in the first read after a person approves it. Store it at once: `references/agent-rules.md`.

## Which credential where

| Part of the system | Credential | Environment variable |
|---|---|---|
| Server code that evaluates and reports outcomes | Restricted key with `operations:general` | `ABUSEZERO_SECRET_KEY` |
| A server that also manages benefits or policies | Restricted key with both, or a secret key | `ABUSEZERO_SECRET_KEY` |
| Pages | Publishable key | Any public variable the product's framework uses |
| Webhook handler | The endpoint's signing secret | `ABUSEZERO_WEBHOOK_SECRET` |
| CI and scheduled jobs | Machine client | `ABUSEZERO_CLIENT_ID`, `ABUSEZERO_CLIENT_SECRET` |
| You, the agent, on this machine | Your CLI sign-in, stored by the CLI | None: the CLI keeps it in a file only this account can read |
| You, the agent, in a cloud runner | A machine client the person's workspace created for you | `ABUSEZERO_CLIENT_ID`, `ABUSEZERO_CLIENT_SECRET` |

## Sending a credential

```bash
curl https://api.abusezero.com/v1/benefits \
  -H "Authorization: Bearer $ABUSEZERO_SECRET_KEY"
```

An OAuth access token also names the workspace:

```bash
curl https://api.abusezero.com/v1/benefits \
  -H "Authorization: Bearer $ABUSEZERO_ACCESS_TOKEN" \
  -H "AbuseZero-Workspace: 59670872302871291997"
```

## Name your agent

An agent can say who it is with each request: its own name and a run ID, through the `AbuseZero-Agent` header, `ABUSEZERO_AGENT` in the CLI or the MCP client's own name. AbuseZero shows them in audit events and request logs as the agent reported them, so the person can see which agent did what. They're self-reported, so they're never used for access or decisions. Send them; they make the audit trail readable.

## Refusals

| Code | Meaning | What to do |
|---|---|---|
| `KEY_PERMISSION_DENIED` | The API key lacks the scope. | Use a key with the scope. For `operations:management`, use a person's OAuth sign-in. |
| `OAUTH_SCOPE_REQUIRED` | The sign-in or machine client lacks the scope. | Ask the person for more access: `references/playbooks/ask-for-more-access.md`. |
| `PERMISSION_REQUIRED` | The member lacks the permission or role. | Ask the workspace owner or an admin. |
| `WORKSPACE_REQUIRED` | An OAuth request has no workspace. | Send `AbuseZero-Workspace`, or select a workspace on the MCP server. |
| `WORKSPACE_ACCESS_DENIED` | The credential can't reach that workspace, or the member is suspended in it. | Choose a workspace the credential belongs to. If suspended, contact the workspace's owner. |

Read more: https://docs.abusezero.com/docs/keys-and-access and https://docs.abusezero.com/docs/api-reference/authentication
