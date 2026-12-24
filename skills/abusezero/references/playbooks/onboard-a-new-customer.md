# Onboard a new customer

Use this when the person has no AbuseZero account yet. You prepare everything in chat, the person approves and pays on one screen, and you set up the rest alone.

## 1. Agree the plan in chat

1. Read the plans and prices from the public API, which needs no key:

   ```bash
   curl -s https://api.abusezero.com/v1/public/pricing
   ```

2. Ask what the product gives away and roughly how many claims a month it expects. Explain the options in a few lines: Builder buys credit packs as it goes; Pro and Scale are monthly or yearly subscriptions with an allowance; a custom plan, which the pricing page calls Enterprise, is arranged with AbuseZero's team. Use only the names, prices and allowances the API returned.
3. Agree three things with the person: the plan and period (or, for Builder, a credit pack), and the workspace name, usually the product's name.
4. Read the exact price of that choice from the price read (`GET https://api.abusezero.com/v1/public/pricing/quote` with `plan` and `interval`, or with `plan=payg` and the pack's `amount`). The server works out the total. Tell the person the amount it returned, never one you added up. When the person chose Builder without naming an amount, there's nothing to quote: the screen shows the default pack and what's due, and they can change it there.
5. The same read returns `agent_setup_bonus_credits`: the agent setup bonus for that plan and period. Tell the person it's added after their first payment, because you're setting the workspace up for them.

Never talk a person out of a plan they want, and never promise a price, an allowance or credits the API didn't return.

## 2. Start the onboarding session

```bash
npx abusezero@latest setup --workspace-name "Acme" --plan pro --interval month
```

`--plan` is `payg` (Builder), `pro` or `scale`. For Pro and Scale, pass `--interval month` or `--interval year`. For Builder, pass `--credit-pack-amount` (in US cents, so `5000` is fifty US dollars) only when the person named an amount; leave it out otherwise, and AbuseZero's default credit pack applies. The person's screen suggests a currency from where they are, and they can change it; you don't choose one. `npx abusezero@latest setup --help` lists every option.

The same session can be started over the AbuseZero REST API, or without signing in over MCP at the public endpoint `https://mcp.abusezero.com/mcp/public`: `abusezero_start_onboarding`, then `abusezero_get_onboarding_status` (see `references/tables/actions.md`). The session's `secret` is yours alone: never show it to the person or put it in chat.

`setup` opens the link in the person's browser and prints it. If your tool run stops while it waits, run `npx abusezero@latest setup --resume` to carry on waiting for the same session.

## 3. Give the link in chat

Even though the browser opened, give the person the link plainly in chat, with what it covers:

> Open this link to set up your AbuseZero workspace "Acme" on Pro, monthly: `<the link>`. You can check and change each detail before you pay. Setup carries on by itself as soon as you've paid.

The person first reviews what you prepared and can change any of it there: the workspace name, the plan with its period or credit pack, and the scopes, with all three scopes on. The screen shows what's due today and the credits it adds, and asks them to continue only if they asked their agent to set up AbuseZero. Then they sign in, or create an account, unless they're signed in already. Then they pay on one screen, under one line that repeats the final terms. If their bank asks them to confirm the charge, the secure payment page opens for it. The screen then shows a success state and can be closed.

If the person has a custom plan code from AbuseZero's team, they redeem it on the same screen instead of paying: they select **Have a code? Redeem it here**, sign in if they aren't already, and enter the code there. Tell them this when you give the link. Never ask for the code in chat, and never check or handle it yourself. A code doesn't add the agent setup bonus.

## 4. Wait for the result

`setup` waits until the person pays, declines or lets the link expire. The link works once, and it expires.

| Result | What you do |
|---|---|
| Paid, or a custom plan code redeemed | You receive a sign-in for the new workspace with the scopes the person kept on. The workspace is selected. After a code, read the plan it gave before anything else, since it may not be the one you agreed: `npx abusezero@latest billing plan` and `npx abusezero@latest billing enterprise-plans`. Carry on with step 5. |
| Declined | Ask the person what to change, then start a new session. Don't reuse the old link. |
| Expired | Offer a new link. If the person already paid, ask them to sign in with `npx abusezero@latest login` instead, then carry on with step 5. |

Over the REST API or MCP, collect the sign-in within a day of the payment. After that, or once the person ended their sign-ins, for example by resetting their password, the session reads `expired` and the sign-in can't be collected. If the person paid, ask them to sign in with `npx abusezero@latest login`. Otherwise, start a new session if they still want to go ahead.

If the person changes the plan, period, pack or name before opening the link, start a new session with the new details. Give them the new link and tell them to ignore the old one, which expires on its own.

Only the agent that started the session can collect its access, and the access reaches only the workspace it creates. AbuseZero emails the person that a new app was connected, and the connection appears in **Developers → OAuth apps** with **Disconnect**.

## 5. Set everything else up

Follow `references/playbooks/protect-the-first-benefit.md`:

1. Create the server's restricted key and store it in the env file.
2. Install `abusezero` and write the evaluation code at every claim path.
3. Create the benefits.
4. Add browser protection.
5. Add the AbuseZero section to AGENTS.md.
6. Run a dry-run evaluation and read the integration status.

The first-workspace survey is skipped for agent onboarding. The workspace gets the agent setup bonus after its first successful purchase, once. Quote only the `agent_setup_bonus_credits` the API returned; once it's granted, the session's status reports what it added.

## Explaining the screen's safety to the person

If the person asks why they can trust the link:

- Only the agent that started the session can collect the access.
- They should continue only if they asked their agent to set up AbuseZero.
- The link expires, works once and has a **Decline** button.
- The access reaches only the workspace the onboarding session creates.
- An email confirms the new connection, and **Developers → OAuth apps** can disconnect it at any time.

## Another workspace for an existing customer

A person who already has an account and wants a new workspace uses the same `setup` and the same screen; they sign in to their existing account at the sign-in step, or skip it when they're signed in already. Each workspace is its own billing customer, so a new one always starts with the person paying. It also gets the agent setup bonus after its first successful purchase.
