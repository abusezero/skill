# Members and roles

Members are the people in a workspace. Each workspace has exactly one owner. Roles and permissions decide what each member, and each agent acting for them, can do.

## Roles

| Role | Can do |
|---|---|
| Owner | Everything, including the owner-only actions: billing, deleting the workspace and transferring ownership. |
| Admin | Every permission except the owner-only actions. Only the owner promotes, invites, demotes or removes admins. |
| Developer, viewer | The permissions granted to them. |

## Permissions

| Permission | Covers |
|---|---|
| Reveal personal identifiers | Reading retained evidence; exports with evidence |
| Export data | Evaluation exports |
| Delete matching history | User-history deletions and their dry runs |
| Manage integrations, lists, and imports | Allow and block lists, custom identifiers, imports, outcome reports, evaluations, dry-run evaluations, simulations, replays and audit logs |
| Publish policies and benefits | Creating, changing and deleting custom policies and benefits |
| Create and revoke keys | API keys and machine clients |
| Manage members | Inviting, changing and removing members, and resending or canceling invitations. The owner and admins only; it can't be granted |

Over a person's sign-in, an action needs both the scope and the member's permission. API keys and machine clients use their scopes instead. An API key can only list members and invitations. A machine client can also ask for a change, which a person approves. A refusal for a permission returns `PERMISSION_REQUIRED`: ask the workspace owner or an admin to do it, or to grant the permission.

## Team seats

A plan includes a number of team seats, the owner included. Team seats come only from plans: to get more, upgrade. Read the plan's team seats before inviting several people.

## What you can do through the API

Any credential with `operations:general`, an API key or machine client included, lists members and invitations.

With `operations:management` over a member's own sign-in, and as far as that member may:

- ask to invite a member, change a member's role or permissions, or remove a member. The owner or an admin approves it before anything changes: `references/concepts/approval-requests.md`;
- resend or cancel an invitation, which happens at once.

Only the owner invites, promotes, demotes or removes admins, and only the owner approves those requests. Once an invitation is approved, AbuseZero emails the person, who accepts it themselves in the dashboard.

## What stays with the person

- **Accepting or declining an invitation**, including entering an invite code: the invitee's own choice.
- **Ownership transfers**: the owner starts one for an existing admin, and the owner, then the admin, approve it, each themselves, in the dashboard.
- **Leaving a workspace** ends only the person's own access, and their agent's. A person can do it themselves; an agent can do it for the person it acts for.

## When someone leaves

A member who leaves or is removed loses access at once, and their OAuth sign-ins for the workspace stop working there. Keys and machine clients belong to the workspace, so they keep working. If the departing person knew a secret, rotate it: `references/playbooks/rotate-keys.md`.

Read more: https://docs.abusezero.com/docs/keys-and-access#workspaces
