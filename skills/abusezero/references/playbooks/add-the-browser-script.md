# Add the browser script

Connect the product's claim pages to browser protection. Read `references/concepts/browser-protection.md` first.

## 1. List the sites

AbuseZero accepts browser data only from HTTPS sites in the workspace's site list. Read it, then add every site where people claim a benefit:

```bash
npx abusezero@latest browser-collection get
npx abusezero@latest browser-collection update --input sites.json
```

The update sends the whole list with the current `revision`, as `GET /v1/browser-collection` returned it. Over a person's sign-in it needs the owner or admin role.

## 2. Read the publishable key and the snippet

The publishable key (`pk_…`) is safe in page source. Read it, and the ready-made snippet for a page, with `GET /v1/browser-collection/script`, the MCP tool `abusezero_get_browser_script`, `npx abusezero@latest browser-collection script` or the Node.js SDK's `browserScript()`, or have the person copy it from **Developers → API & Webhooks → API keys**. Put it in a public environment variable of the product's framework.

## 3. Load the SDK once

The npm browser import loads the versioned script from abusezero.com. For a server SDK in another language, use the standalone script on the page. Both options use one installed package.

```ts title="app/abusezero.ts"
import { init } from "abusezero/browser";

init({ key: process.env.NEXT_PUBLIC_ABUSEZERO_PUBLISHABLE_KEY! });
```

Call `init` once when the app starts, on every page that leads to a claim.

## 4. Observe when the person submits the claim

```ts title="app/trial-form.ts"
import { observe } from "abusezero/browser";

export async function submitTrial(trialId: string) {
  const { deviceToken } = await observe({ key: process.env.NEXT_PUBLIC_ABUSEZERO_PUBLISHABLE_KEY!, claimId: trialId });
  await fetch("/api/trial", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ trialId, deviceToken }) });
}
```

- Use the same claim ID in the browser and on the server.
- Always send `deviceToken`, whatever its status. When there's no browser data, it carries the reason.
- Send it to the server straight away; the server evaluates the claim with it as `identifiers.device_token`.

## 5. Pages without a bundler

Load the standalone script with the publishable key in its address. Read the current address from `GET https://api.abusezero.com/v1/public/versions` (`browser_script.url`): it includes the version.

```html
<script type="module" src="<browser_script.url>?key=pk_…"></script>
<script type="module">
  import { observe } from "<browser_script.url>?key=pk_…";
  const claimId = document.querySelector("#claim-id").value;
  const { deviceToken } = await observe({ key: "pk_…", claimId });
  document.querySelector("#device-token").value = deviceToken;
</script>
```

When the package is upgraded, update every page to the new address.

## 6. Content Security Policy and consent

- If the site sets a Content Security Policy, add the sources under **Content Security Policy** in **Developers → Browser SDK → Script → View install code**, exactly.
- When the script doesn't load on the page, because the product's consent tool kept it from loading or the browser couldn't fetch it, send `unavailable:not_loaded` as the device token.

## 7. Verify

Submit a claim on each page, then read the evaluation: `browser_data` is `collected` and `inputs.device` is `received`. Read browser collection: the sites are seen, and `issue` is `null`. Fix anything else with the browser data table in `references/tables/errors.md`.

Add where the script is loaded to the AGENTS.md note.

Read more: https://docs.abusezero.com/docs/guides/set-up-browser-protection and https://docs.abusezero.com/docs/tools/browser-sdk
