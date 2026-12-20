# Browser protection

Browser protection connects the product's pages to AbuseZero's device intelligence. The AbuseZero browser SDK runs on the page where a person claims a benefit, returns a device token for that claim, and the product's server sends the token with the evaluation. Every device is then checked against the workspace's full claim history, and matches appear in the evaluation's association graph.

## The three parts

1. **The page** loads the browser SDK with the workspace's publishable key, once, and calls `observe()` with the claim's ID when the person submits the claim:

   ```ts
   import { init, observe } from "abusezero/browser";

   init({ key: "pk_…" }); // once, when the app starts

   const { deviceToken } = await observe({ key: "pk_…", claimId: trialId });
   // Send deviceToken to the server with the claim.
   ```

2. **The server** sends the token unchanged as `identifiers.device_token` in the evaluation, with the same `claim_id`.
3. **The site list.** AbuseZero accepts browser data only from HTTPS sites in the workspace's site list: **Developers → Browser SDK**, or `PATCH /v1/browser-collection`.

Pages without a bundler load the standalone script from abusezero.com instead. Its address includes the package version; read the current one from `GET https://api.abusezero.com/v1/public/versions` (`browser_script.url`), and update every page when the version changes.

## What AbuseZero handles

- **Always a token.** `deviceToken` always comes back. When there's no browser data, for example because the visitor declined consent or a blocker stopped the script, the token carries the reason instead, and the evaluation still runs with everything else.
- **Bound to one claim.** A token belongs to the claim ID it was collected for (`DEVICE_TOKEN_SCOPE` otherwise) and works once (`DEVICE_TOKEN_USED` otherwise).
- **Expiry.** A token that reaches the evaluation too late is recorded as `expired`. Send it with the claim straight away.
- **Version checks.** Pages running a browser SDK version AbuseZero no longer accepts show as `sdk_outdated`.
- **Watch over the setup.** Browser collection reports the one issue that most needs fixing, such as `script_missing`, and what recent evaluations received.

## Consent

When the script doesn't load on the page, because the product's consent tool kept it from loading or the browser couldn't fetch it, the page sends `unavailable:not_loaded` as the device token, and the evaluation records `not_loaded`. When the visitor declines consent, the token records `consent_declined`. Both are expected; nothing needs fixing. The browser SDK's consent options are in https://docs.abusezero.com/docs/tools/browser-sdk#consent. Which consent the product asks for is the person's decision; wire the option to whatever their consent tool decides.

## Content Security Policy

If the product's site sets a Content Security Policy, copy the sources under **Content Security Policy** in **Developers → Browser SDK → Script → View install code** into it. Read them there or from the browser script snippet; don't guess them.

## What the evaluation reports

`browser_data` on the evaluation says what reached it: `collected`, `not_sent`, `not_passed_on`, `site_not_listed`, `sdk_outdated`, `expired`, `not_loaded`, `consent_declined`, `blocked`, `timed_out` or `failed`. Each status and its fix is in `references/tables/errors.md`. `inputs.device` is `received` when the token reached the evaluation.

## Calls

| Task | REST | CLI | Scope |
|---|---|---|---|
| Read sites, where the script was seen and recent browser data | `GET /v1/browser-collection` | `abusezero browser-collection get` | `operations:general` |
| Update the site list | `PATCH /v1/browser-collection` | `abusezero browser-collection update` | `operations:configuration` |

Updates send the current `revision`; a stale one returns `REVISION_CONFLICT`. Over a person's sign-in, changing the site list needs the owner or admin role.

Read more: https://docs.abusezero.com/docs/concepts/browser-protection and https://docs.abusezero.com/docs/guides/set-up-browser-protection
