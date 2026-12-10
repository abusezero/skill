# Import claim history

Bring in the benefits the product granted before AbuseZero, so earlier users are recognized from their first claim. Read `references/concepts/claim-history-imports.md` first.

## 1. Find the history

Ask the person where earlier grants live: a table of trials, a credits ledger, a coupons table, a payments export. For each benefit, find the user's email, the date it was granted, and when available the user ID, the claim's own ID and the payment method's fingerprint. Only rows for benefits actually granted belong in the import.

The benefits must exist in the workspace first.

## 2a. From the product's database

Send up to 1,000 rows per request, each batch with its own idempotency key:

```ts
import { abusezero } from "./lib/abusezero";

const job = await abusezero.importClaimHistory(
  {
    benefit: "pro_trial",
    time_zone: "Europe/London",
    file_name: "Trials before AbuseZero, batch 1",
    rows: [
      { subject: { email: "jordan@example.com", external_id: "user_4821" }, granted_on: "2025-03-14", claim_id: "trial_1029" },
      { subject: { email: "sam@example.com" }, occurred_at: "2025-04-02T09:15:00+01:00" },
    ],
  },
  "import-trials-batch-1",
);
```

Read rows in pages from the database and send each page as one batch. Keep each batch's key with its page, so a retried batch never adds twice.

## 2b. From a CSV file

1. Create the upload: `POST /v1/imports/csv` with the benefit (when the file has no `benefit` column), the time zone, a file name and the row count. The response holds the import's `id`, an upload `url` and its `upload_headers`.
2. `PUT` the file to `url` with exactly those headers, straight away: the address is short-lived. If it expires, retry the create call with the same idempotency key for a fresh one.
3. The upload starts the checks on its own.

With the CLI, the file goes up in a second step:

```bash
npx abusezero@latest imports create-csv --benefit pro_trial --time-zone Europe/London --file-name trials-2025.csv --rows 1204 --idempotency-key import-csv-trials-2025 > upload.json
curl --fail -X PUT --data-binary @trials-2025.csv -H "Content-Type: text/csv" -H "If-None-Match: *" "<url from upload.json>"
```

Send one `-H` for each header in `upload_headers`, exactly as given: the two above are an example. `--rows` is the file's row count.

A spreadsheet in XLSX, XLS or ODS, or in another layout: convert it to the CSV format first, or ask the person to import it in the dashboard (**Data import**), where columns are matched in the browser.

## 3. Wait until it's ready to review

```bash
npx abusezero@latest imports get <import_id>
```

Read it until `state` is `ready_to_review`. `progress` shows the checking. `failed` carries a `failure.code` that says what to fix, such as `csv_columns` or `row_limit`.

## 4. Review the problems

When `rows.attention` isn't zero:

```bash
npx abusezero@latest imports problems <import_id> --output table
```

Each problem gives the row number, its kind and the field, never the value. Fix those rows in the source. Either discard this import and send the corrected batch, or confirm this one and send the corrected rows in a new import. Tell the person how many rows need attention and why, before you confirm.

## 5. Confirm

```bash
npx abusezero@latest imports confirm <import_id>
```

The ready rows are added; rows needing attention are skipped. The import moves to `adding`, then `added`. Once confirmed, it runs to the end and can't be discarded. Sending `confirm: true` with an import from code skips the review step; use it only when the person agreed to add ready rows without review.

## 6. Verify

Read the import once it's `added`: `rows.added` were added, `rows.present` were already there, `rows.skipped` were skipped. Then run a dry-run evaluation for an imported user: the result reflects their earlier claim. Note the import in the AGENTS.md note.

## To undo

A confirmed import can't be discarded. To remove claim history that was added, delete the affected users' history: `references/playbooks/delete-a-users-history.md`.

Read more: https://docs.abusezero.com/docs/guides/import-claim-history
