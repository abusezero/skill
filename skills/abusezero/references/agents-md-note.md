# The AbuseZero section of AGENTS.md

The project's AGENTS.md holds a short AbuseZero section, so the next agent session, yours or another agent's, picks up where the last one stopped. `npx abusezero@latest skill install` adds it, and you keep it current.

## Format

The section sits between two marker lines. Nothing outside the markers belongs to it, and nothing inside them belongs to anyone else.

```markdown
<!-- abusezero:start -->
## AbuseZero

This project uses AbuseZero, the abuse prevention API for SaaS. Before any AbuseZero work, check for a newer AbuseZero skill (`npx abusezero@latest skill status`), then read it. Keep this section current.

- Workspace ID: not set up yet
- Protected benefits: not set up yet
- Evaluations are called in: not set up yet
- Outcome reports are sent from: not set up yet
- Environment variables: not set up yet
- Credentials: not set up yet
- Webhook endpoint and handler: none
- Dry-run: `npx abusezero@latest evaluations dry-run --benefit <key> --claim-id <new id> --subject '{"external_id":"<user id>","email":"<name>@example.com"}'`
- Skill version: <version>
- Last updated: <YYYY-MM-DD>
<!-- abusezero:end -->
```

## Fill it in as you work

| Line | What it holds | Example |
|---|---|---|
| Workspace ID | The 20-digit ID of the workspace this project uses | `23242363925858861765` |
| Protected benefits | Each benefit's key, what it protects and its mode | `pro_trial` (14-day Pro trial, protect), `signup_credits` (observe) |
| Evaluations are called in | The files and functions that evaluate claims | `server/billing/start-trial.ts` `startTrial()` |
| Outcome reports are sent from | Where outcomes are reported, or "not needed" for benefits that assume grants | `server/billing/checkout-webhook.ts` |
| Environment variables | Variable names and where each is set, never values | `ABUSEZERO_SECRET_KEY` (server, `.env.local` and the host's secrets), `NEXT_PUBLIC_ABUSEZERO_PUBLISHABLE_KEY` (pages) |
| Credentials | Which credential each part uses | Server: restricted key with `operations:general`. CI: machine client. Pages: publishable key. |
| Webhook endpoint and handler | The endpoint URL and the file that verifies and handles it | `https://example.com/webhooks/abusezero`, `app/api/webhooks/abusezero/route.ts`, secret in `ABUSEZERO_WEBHOOK_SECRET` |
| Dry-run | The exact command that runs a dry-run evaluation for this project's main benefit | as above, with the real benefit key |
| Skill version | The version of the skill installed for this project | set by the installer |
| Last updated | The date you last changed this section | `2026-11-11` |

When something is agreed but not built yet, say so on its line, such as `pro_trial` (planned: evaluation not called yet), and change it once it's done.

Add a line when the project needs one, such as `- Browser script: loaded in app/layout.tsx` or `- Imports: claim history imported on 2026-11-11, import 57572473379745697444`. Keep the section short: a few lines a new session can read in seconds. Details belong in the code.

## Rules

- **Names, never values.** The section names environment variables and files. It never holds a key, a secret, a password or a token.
- **Update it in the same step as the change.** A new benefit, a moved evaluation call, a new key variable, a new webhook endpoint or a different workspace each update their line, and `Last updated`.
- **Keep the markers.** The installer finds the section by them. Don't rename the heading inside them or move them apart.
- **Re-running the installer keeps your lines.** It rewrites only `Skill version` and `Last updated`, adds any standard line that's missing, and leaves everything else in the section as you wrote it.
- **One section per project.** In a monorepo, keep one section in the root AGENTS.md and name each package's files in it.

## Pointers in other instruction files

Some agents read their own instruction file instead of AGENTS.md. The installer gives each of these a single line that points to the section, never a copy:

| File | Agent |
|---|---|
| `CLAUDE.md` | Claude Code |
| `GEMINI.md` | Gemini CLI |
| `.cursor/rules/abusezero.mdc` | Cursor |
| `.github/copilot-instructions.md` | GitHub Copilot, when the file already exists |

The line reads: `AbuseZero: read the AbuseZero section of AGENTS.md and the abusezero skill before any AbuseZero work.` Keep it as it is. `--no-agents-md` skips AGENTS.md and every pointer.
