# Getting started

## Two ways in

If the person gives you a workspace ID and says they’ve already paid for or activated it in the dashboard, start at [Continue setup after dashboard onboarding](../SKILL.md#continue-setup-after-dashboard-onboarding).

For other setup requests, ask whether the person already has an AbuseZero account.

| The person | Run | What happens |
|---|---|---|
| Has no account yet | `npx abusezero@latest setup` | You agree the plan, the period or credit pack and the workspace name in chat. The command opens the approval screen, where the person checks and changes each detail, signs in or signs up, and pays. You then receive a sign-in with all three scopes for the new workspace and set up everything else. `references/playbooks/onboard-a-new-customer.md` |
| Has an account | `npx abusezero@latest login` | The person signs in and approves your access on the approval screen, choosing the workspace. You receive a sign-in with all three scopes, limited by their role in that workspace. `references/playbooks/connect-an-existing-customer.md` |

On a machine without a browser, `npx abusezero@latest login --device` shows a link and a code instead. Give both to the person in chat.

Always run the CLI as `npx abusezero@latest …` unless the project pins its own version, so you use the newest commands.

## Install or update this skill

```bash
npx abusezero@latest skill install
```

The command installs the skill, or updates it when it's already there. It downloads the newest skill from abusezero.com and checks every file's digest before writing anything, so even an older CLI installs the newest skill.

| Option | What it does |
|---|---|
| *(none)* | Installs into the current project for every agent found on this machine or in the project. With none found, installs into `.agents/skills/abusezero`, which many agents read. |
| `--agent <name>` | Installs for one agent only. Repeat it for several. The names are in `references/tables/agents.md`. |
| `--global` | Installs into each agent's folder for the whole machine, instead of the project. |
| `--no-agents-md` | Leaves AGENTS.md and the other instruction files alone. |

In a project, the command also adds the AbuseZero section to the project's AGENTS.md, creating the file when it doesn't exist, and gives the instruction files of the agents it installs for (CLAUDE.md, GEMINI.md, Cursor rules and GitHub Copilot instructions) a one-line pointer to it. It never copies the skill into those files. `references/agents-md-note.md` describes the section.

`npx abusezero@latest skill status` shows each installed copy, its version and whether a newer one exists.

The skill is also on the web, as one Markdown file at `https://abusezero.com/skill.md` (the same as `https://abusezero.com/skill`), and each file on its own at `https://abusezero.com/skill/<path>`, such as `https://abusezero.com/skill/references/agent-rules.md`.

## Install the package in the product

```bash
npm install abusezero
```

One npm package holds the server SDK, the browser SDK, the CLI and the local MCP server:

| Entry point | Runs in | Use it to |
|---|---|---|
| `abusezero/server` | Node.js 22 or later, on the product's server | Evaluate claims, report outcomes, verify webhooks and manage the workspace. |
| `abusezero/browser` | The product's pages, through a bundler | Collect the device token with `observe()`. |
| `abusezero` command | Node.js 22 or later | The AbuseZero CLI and the local MCP server. |
| Standalone browser script | Pages without a bundler | The same as `abusezero/browser`, loaded from abusezero.com. Read its current address from `GET https://api.abusezero.com/v1/public/versions` (`browser_script.url`). |

Server code never loads in the browser, and the browser entry point never loads server code or credentials. Python servers use the AbuseZero Python SDK (`python -m pip install abusezero`, PyPI), Go servers use the AbuseZero Go SDK (`go get github.com/abusezero/abusezero-go`), PHP servers use the AbuseZero PHP SDK (`composer require abusezero/abusezero-php`), and Ruby servers use the AbuseZero Ruby SDK (`gem install abusezero`, RubyGems). Other server languages call the AbuseZero REST API directly.

## Choose the credential for each job

| Job | Credential | Why |
|---|---|---|
| You, setting up and maintaining the workspace | Your OAuth sign-in from `setup` or `login` | It can hold all three scopes, including `operations:management`, and acts for the person who approved it. |
| The product's server, evaluating claims and reporting outcomes | A restricted key with `operations:general` | It needs nothing more. Store it as `ABUSEZERO_SECRET_KEY`. |
| A server or tool that also changes benefits and policies | A restricted key with `operations:general` and `operations:configuration`, or a secret key | A secret key holds both: broad access, but never management. |
| The product's pages | The publishable key (`pk_…`) | It only sends browser data, so it's safe in page source. |
| CI, scheduled jobs and cloud agents that run without a person | A machine client | It belongs to the workspace, keeps working when people leave, and holds `operations:general`, `operations:configuration` or both. |
| An AI app working with the workspace | The AbuseZero MCP server, signed in with OAuth | The person approves it once; the app sees only the tools its scopes allow. |

Details: `references/concepts/scopes-and-credentials.md`.

## Connect over MCP

The AbuseZero MCP server is remote, at `https://mcp.abusezero.com/mcp`, and works with any client that supports the standard Streamable HTTP transport. Name it `abusezero`. Most apps take the address as `url` under `mcpServers`:

```json
{
  "mcpServers": {
    "abusezero": { "url": "https://mcp.abusezero.com/mcp" }
  }
}
```

Other apps name the field `serverUrl` or `httpUrl`, list servers under `servers` with `"type": "http"`, or add servers in their settings or with a command. Check the app's MCP settings for its shape.

For clients that only start local servers, run the local server from the package. It needs Node.js 22 or later, uses the CLI's sign-in and connects to the remote server, so its tools are identical:

```json
{
  "mcpServers": {
    "abusezero": { "command": "npx", "args": ["-y", "abusezero@latest", "mcp"] }
  }
}
```

On Windows, if the app can't find `npx`, use `"command": "cmd"` with `"args": ["/c", "npx", "-y", "abusezero@latest", "mcp"]`. A sign-in made with `abusezero login` after the app started is picked up without a restart.

Before anyone signs in, connect to the public endpoint, `https://mcp.abusezero.com/mcp/public`. It offers only the public tools, such as plans and prices, docs and help, and starting agent onboarding. `https://mcp.abusezero.com/mcp` asks for a sign-in or a key first. The local server offers the public tools until there's a sign-in.

A new OAuth connection with one workspace uses it automatically. Otherwise, or after the person leaves the workspace it was using, tools return `WORKSPACE_REQUIRED` until you call `abusezero_list_workspaces`, then `abusezero_select_workspace`; the choice is remembered for the connection. The result of every change names its workspace, as `workspace_id` and `workspace_name`. `abusezero_get_connection_context` shows the workspace in use and where it came from. The MCP server's instructions also carry the latest skill version.

## Choose the workspace

A sign-in can reach several workspaces. Pick one once, and note its ID in the AGENTS.md note:

```bash
npx abusezero@latest workspaces list --output table
npx abusezero@latest workspaces use 23242363925858861765
```

Workspace IDs are 20-digit strings. Over REST, an OAuth access token names the workspace in the `AbuseZero-Workspace` header on every request. API keys and machine clients belong to one workspace, so they never need it.

## Read who you're acting for

`GET /v1/me` says who your sign-in acts for: the person, their role, their permissions and the scopes they granted. `npx abusezero@latest whoami` shows the sign-in and workspace in use. Read these before an action that needs a role, and when an action is refused.

## Public reads, without signing in

Everything public comes from `https://api.abusezero.com/v1/public/`, with no key: plans and prices, the exact price of a choice, docs pages and help articles, actions and scopes, error and reason codes, webhook event types, conditions, the glossary, legal documents, the changelog, the latest versions, service status and how to reach AbuseZero's team. The same reads work on the AbuseZero MCP server and in the AbuseZero CLI without signing in. Use them before the person has an account, for example to agree a plan.
