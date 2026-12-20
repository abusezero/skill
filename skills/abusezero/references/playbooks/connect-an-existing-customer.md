# Connect to an existing customer's account

Use this when the person already has an AbuseZero account.

## 1. Sign in

```bash
npx abusezero@latest login
```

The command opens the approval screen in the browser and prints its link. Give the link to the person in chat too:

> Open this link to connect this agent to AbuseZero: `<the link>`. Sign in, pick the workspace, and approve. All three access scopes start on; keep them on so setup can finish without asking again.

On the approval screen, the person signs in and sees a workspace picker, with the most recent workspace, or the only one, selected, and all three scopes on. Turning one off shows a warning to keep it on. They approve, and the screen shows a success state.

The browser sign-in finishes on this computer, so it works only when the person approves on it. When this computer has no browser, or the person approves from another computer (for example, you run on a remote server), use the device sign-in:

```bash
npx abusezero@latest login --device
```

It shows a link and a code. Give both to the person in chat. They open the link, check the code matches or enter it if it isn't filled in, and approve it. If the code expires before they approve, run it again and give them the new link and code.

## 2. Check what you can do

```bash
npx abusezero@latest whoami
```

`GET /v1/me` returns who your sign-in acts for: the person, their role, their permissions and the scopes they granted. Read it once and keep it in mind:

- **Owner:** everything, including billing.
- **Admin:** everything except billing, deleting the workspace and transferring ownership.
- **Developer or viewer:** only what they were granted.

When an action is refused with `PERMISSION_REQUIRED`, the person's role doesn't allow it. Tell them which action and ask them to have the workspace owner or an admin do it, or grant them the permission. When it's refused with `OAUTH_SCOPE_REQUIRED`, ask for more access: `references/playbooks/ask-for-more-access.md`.

## 3. Choose the workspace

If the person approved one workspace, it's selected. With several:

```bash
npx abusezero@latest workspaces list --output table
npx abusezero@latest workspaces use <workspace_id>
```

Write the workspace ID into the AGENTS.md note.

## 4. Read what already exists

Before you change anything, read the current setup and compare it with the AGENTS.md note:

```bash
npx abusezero@latest benefits list --output table
npx abusezero@latest policies list --output table
npx abusezero@latest webhook-endpoints list --output table
npx abusezero@latest browser-collection get
```

Then read the integration status. Report to the person in a few lines what's set up, what's missing and what you propose.

## Other ways to connect

- **An AI app over MCP:** add `https://mcp.abusezero.com/mcp` as a remote MCP server. The app opens the same approval screen.
- **CI or a cloud runner:** a machine client (`references/concepts/scopes-and-credentials.md`). You ask for it, and a member with **Create and revoke keys** approves it (`references/concepts/approval-requests.md`). Its secret goes into the runner's secret settings as `ABUSEZERO_CLIENT_SECRET`, with `ABUSEZERO_CLIENT_ID`.
- **A new workspace:** the onboarding approval screen, already signed in: `references/playbooks/onboard-a-new-customer.md`.

## When the sign-in ends

An agent sign-in renews on every use and ends after a year unused, or when the person disconnects it, resets their password, signs out everywhere or leaves the workspace. Requests then fail with `INVALID_ACCESS_TOKEN`. Run `npx abusezero@latest login` again and give the person the new link.
