# Agents the installer supports

`npx abusezero@latest skill install` installs the skill into an `abusezero` folder inside each agent's skills folder. Without `--agent`, it installs for every agent it finds installed on the machine or used in the project, and with none found, into `.agents/skills/abusezero`, which many agents read. Several agents share `.agents/skills`, so one copy serves them all. `--global` writes the machine folders instead of the project's.

| Agent | `--agent` | Project folder | Machine folder (`--global`) | Pointer file |
|---|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills` | `~/.claude/skills` | `CLAUDE.md` |
| Codex | `codex` | `.agents/skills` | `~/.agents/skills` |  |
| Cursor | `cursor` | `.agents/skills` | `~/.cursor/skills` | `.cursor/rules/abusezero.mdc` |
| Gemini CLI | `gemini-cli` | `.agents/skills` | `~/.gemini/skills` | `GEMINI.md` |
| GitHub Copilot | `github-copilot` | `.agents/skills` | `~/.copilot/skills` | `.github/copilot-instructions.md`, when it exists |
| Windsurf | `windsurf` | `.windsurf/skills` | `~/.codeium/windsurf/skills` |  |
| Cline | `cline` | `.agents/skills` | `~/.agents/skills` |  |
| Antigravity | `antigravity` | `.agents/skills` | `~/.gemini/config/skills` |  |
| OpenClaw | `openclaw` | `skills` (only with `--agent`) | `~/.openclaw/skills`, or `~/.clawdbot/skills` or `~/.moltbot/skills` when that one exists |  |
| OpenCode | `opencode` | `.agents/skills` | `~/.config/opencode/skills` |  |
| Amp | `amp` | `.agents/skills` | `~/.config/agents/skills` |  |
| Roo Code | `roo` | `.roo/skills` | `~/.roo/skills` |  |
| Kiro CLI | `kiro-cli` | `.kiro/skills` | `~/.kiro/skills` |  |
| Goose | `goose` | `.goose/skills` | `~/.config/goose/skills` |  |
| Droid | `droid` | `.agents/skills` | `~/.factory/skills` |  |
| Junie | `junie` | `.junie/skills` | `~/.junie/skills` |  |
| Continue | `continue` | `.continue/skills` | `~/.continue/skills` |  |
| Trae | `trae` | `.trae/skills` | `~/.trae/skills` |  |
| Kilo Code | `kilo` | `.agents/skills` | `~/.kilo/skills` |  |
| Augment | `augment` | `.augment/skills` | `~/.augment/skills` |  |
| Zed | `zed` | `.agents/skills` | `~/.agents/skills` |  |
| Warp | `warp` | `.agents/skills` | `~/.agents/skills` |  |
| OpenHands | `openhands` | `.openhands/skills` | `~/.openhands/skills` |  |
| Crush | `crush` | `.crush/skills` | `~/.config/crush/skills` |  |
| Devin | `devin` | `.devin/skills` | `~/.config/devin/skills` |  |

`CLAUDE_CONFIG_DIR` moves Claude Code's machine folder, and `XDG_CONFIG_HOME` moves the folders under `~/.config`. Every agent here also reads the project's AGENTS.md, or its pointer file points there: `references/agents-md-note.md`.
