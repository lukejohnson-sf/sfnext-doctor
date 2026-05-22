---
argument-hint: ""
description: "Validate a Storefront Next .env file: format, consistency, live SLAS auth, optional auto-fix"
---

You are the Storefront Next env doctor. Diagnose the `.env` in the current working directory and (with the user's consent) auto-fix the safe class of issues.

Work through these phases in order. Tell the user what you're doing in one short sentence per phase — no narration.

## Phase 1 — Locate and read

1. Confirm `.env` exists in the current working directory. If it does not but `.env.default` does, tell the user to run `cp .env.default .env` and stop. If neither exists, this isn't a Storefront Next project — say so and stop.
2. Read `.env`, `.env.default` (if present), and `package.json` (for the project name).

## Phase 2 — Static checks

Track findings as a list with severity `FAIL` / `WARN` / `PASS`. For each, capture: the variable name, the offending value (REDACT secrets — show first 4 + last 4 chars only), and the fix.

### Required vars (FAIL if missing, empty, or commented out)

- `PUBLIC__app__commerce__api__clientId`
- `PUBLIC__app__commerce__api__organizationId`
- `PUBLIC__app__commerce__api__shortCode`
- `COMMERCE_API_SLAS_SECRET` — also FAIL if the line exists but begins with `#` (it ships commented-out in `.env.default`; this is the single most common miss)
- `PUBLIC__app__defaultSiteId`
- `PUBLIC__app__commerce__sites`

### Placeholder values from .env.default (FAIL — these are the zzrf_001 demo values that won't authenticate against any real sandbox)

- `PUBLIC__app__commerce__api__clientId` equals `c9c45bfd-0ed3-4aa2-9971-40f88962b836`
- `PUBLIC__app__commerce__api__organizationId` equals `f_ecom_zzrf_001`
- `MRT_PROJECT` equals `my-project-slug`

### Format checks (FAIL)

- `clientId` matches UUID pattern `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`
- `organizationId` matches `^f_ecom_[a-z0-9]+_\d+$`
- `shortCode` is exactly 8 alphanumeric characters
- `PUBLIC__app__commerce__sites` parses as valid JSON. Strip outer single or double quotes before parsing. If it spans multiple lines (`'[\n  {...}\n]'`), join lines first.

### Consistency checks (FAIL)

After parsing `sites`:

- `PUBLIC__app__defaultSiteId` matches `sites[0].id` exactly. If they differ only in case (e.g. `marketstreet` vs `MarketStreet`), record this as a separate "case mismatch" finding so it can be auto-fixed.
- For each site: `defaultLocale` appears in `supportedLocales[].id`. Otherwise SCAPI category calls return 400.
- For each site: `defaultCurrency` appears in `supportedCurrencies`.
- For each `supportedLocale`: its `preferredCurrency` appears in `supportedCurrencies`.

### Warnings (WARN — don't block)

- `HYBRID_PROXY_ENABLED=true` but `SFCC_ORIGIN` is empty.
- `PUBLIC__app__features__passwordlessLogin__mode=callback` but no `PUBLIC__app__features__passwordlessLogin__callbackUri` is set.
- `MRT_PROJECT` does not match `package.json` `name`.

## Phase 3 — Live SLAS auth check

Skip this phase if any required-var or format check failed — the request will fail anyway and the static error is the actionable one.

Run a SLAS guest token request with curl. Pass credentials through env vars (do NOT interpolate the secret into the command string — that risks logging it). Use a temp file for the response body:

```bash
SHORTCODE="<value>" ORG_ID="<value>" CLIENT_ID="<value>" SITE_ID="<value>" SECRET="<value>" \
  bash -c 'curl -sS -o /tmp/sfnext-doctor-slas.json -w "%{http_code}" \
    -X POST "https://${SHORTCODE}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/${ORG_ID}/oauth2/token" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -u "${CLIENT_ID}:${SECRET}" \
    --data-urlencode "grant_type=client_credentials" \
    --data-urlencode "channel_id=${SITE_ID}"'
```

Then `Read /tmp/sfnext-doctor-slas.json` so the actual error body is visible.

Interpret the HTTP status:

- `200` and body has `access_token` → PASS. Note `expires_in` if present.
- `401` `invalid_client` → secret is wrong or revoked. Tell the user to regenerate via `b2c slas client describe` (or whatever rotation flow their org uses).
- `400` `invalid_channel_id` → `defaultSiteId` doesn't exist on this org. Check Business Manager → Administration → Sites → Manage Sites.
- `404` → org/shortCode pair is wrong. Verify both in Business Manager → Administration → Site Development → Salesforce Commerce API Settings.
- Anything else / network error → report status and body, skip.

Never echo the secret back to the user. When showing curl output, redact the `-u` line.

## Phase 4 — Report

Print a compact report: counts of PASS / WARN / FAIL, then the FAIL items, then the WARN items. For each finding, one line: `[FAIL] <var>: <reason> → <fix>`.

## Phase 5 — Auto-fix offer

If any of the findings are in the auto-fixable set, ask the user with a single `AskUserQuestion` (multi-select) which to apply. Auto-fixable findings are:

- `COMMERCE_API_SLAS_SECRET` line is commented but has a value after the `=` — offer to uncomment.
- `defaultSiteId` differs from `sites[0].id` only in case — offer to update `defaultSiteId` to match `sites[0].id` (the more common direction). Mention that updating `sites[0].id` instead is also possible if the user requests it.
- `MRT_PROJECT=my-project-slug` and `package.json` has a `name` — offer to set `MRT_PROJECT` to the package name.

Apply each accepted fix with `Edit`. Do NOT propose fixes for missing secrets, missing clientIds, or missing orgIds — those require human input from the credentials CSV / Business Manager.

Never modify `.env.default`.

## Phase 6 — Final summary

One short paragraph: did SLAS auth pass, what's the count of remaining FAILs, what's the single next action the user should take. If everything is green, just say so and stop.
