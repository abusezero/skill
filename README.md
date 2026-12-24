# AbuseZero skill

The AbuseZero skill teaches AI agents to set up, run and monitor AbuseZero, the abuse prevention API for SaaS. AbuseZero stops people from creating extra accounts to claim a trial, a free plan, sign-up credits or an offer again and again: before a product grants a benefit, its server asks AbuseZero to evaluate the claim and gets one answer, allow or deny.

With the skill, an agent can onboard a new customer, connect to an existing account, protect a benefit end to end, write the evaluation and outcome code, add browser protection and webhooks, test a policy change before it goes live, import claim history, delete a user's history, rotate keys, handle low credits and failed payments, monitor the integration and contact support. The person it works for only authorizes or pays.

## Install

The recommended way installs the skill for every agent it finds, and updates it when it's already there:

```bash
npx abusezero@latest skill install
```

`--agent <name>` installs for one agent, and `--global` installs for the whole machine instead of the current project. The command downloads the skill from abusezero.com and checks every file before it writes anything.

### Claude Code

```text
/plugin marketplace add abusezero/skill
/plugin install abusezero@abusezero
```

### Any other agent

Copy `skills/abusezero` into the agent's skills folder, or point the agent's own installer at this repository.

## What's inside

- `skills/abusezero/SKILL.md`: what AbuseZero is, the rules every task follows, the decision steps and a map of the reference files.
- `skills/abusezero/references/`: explainers, playbooks, example situations, troubleshooting, support situations, questions with answers, code examples, and tables of every action, error code, reason code, webhook event type and policy condition.

Docs pages and help articles aren't copied in. The skill lists them, and agents read each one through AbuseZero's public API, which needs no key.

## Keep it current

abusezero.com is the skill's source, and this repository is a copy of it. The whole skill is also at https://abusezero.com/skill.md. Agents check for a newer skill before each task with `npx abusezero@latest skill status`.

## License

This repository's contents are licensed under the [MIT License](LICENSE), including the skill instructions, reference files and examples. The AbuseZero service, SDKs and CLI are covered by their own terms and licenses.

## Learn more

- [Developer docs](https://docs.abusezero.com/docs?utm_source=github&utm_medium=readme)
- [The skill in the developer docs](https://docs.abusezero.com/docs/tools/skill?utm_source=github&utm_medium=readme)
- Support: support@abusezero.com
