# Contact support

Start with the [support guide](https://abusezero.com/support.md), also included as `references/support.md`, for the current public help and contact workflow. This playbook adds the connected-workspace routes.

Most problems are fixed with `references/troubleshooting.md`. Contact AbuseZero's team when only they can help: a suspended workspace, `service_inactive` or `usage_limit_reached` skips, a lost sign-in factor, a `TEMPORARILY_UNAVAILABLE` that keeps coming back, a custom plan, or anything the docs don't answer.

## Before you write

Gather what the team needs, and never anything secret:

- the workspace ID;
- the `request_id` of each failed request, from the error or the `X-Request-ID` header;
- the error code, the time in UTC, and the action or endpoint;
- what you expected and what happened instead;
- what you already checked.

Never include a key, a secret, a token, a password or personal data beyond what the question needs.

## How to reach the team

| Situation | How |
|---|---|
| Signed in, about the workspace | Open a support ticket with `operations:general`: `POST /v1/support-tickets`, the MCP tool `abusezero_create_support_ticket` or `npx abusezero@latest support-tickets create`. Read your tickets back with `abusezero_list_support_tickets` or `support-tickets list`. |
| No account, or the account can't be reached | The public support contact: `POST https://api.abusezero.com/v1/public/contact/support`, with no key. |
| Buying Enterprise | The public sales contact: `POST https://api.abusezero.com/v1/public/contact/sales`, with no key. Send the person's company, role, monthly claims, needs and timeline when you know them; it takes the same answers as the Enterprise form on the pricing page. |
| Contacts and addresses | `GET https://api.abusezero.com/v1/public/contacts` returns the support, sales and security contacts. |

Read the exact fields of each action from `references/tables/actions.md` or the public actions list. Support replies by email to the address the request gives, usually the person's own.

## A lost sign-in factor

When the person loses their two-factor device and backup codes, they ask for account recovery themselves, by email to support@abusezero.com from their account's email address. AbuseZero's team reviews each request. You can't do this for them.

## After you write

Tell the person in one line that you contacted support, about what, and the reference you received. Note it in the AGENTS.md note if the work waits on the answer.
