# sfnext-doctor

A [Claude Code](https://docs.anthropic.com/claude-code) slash command that diagnoses the `.env` file in a [Storefront Next](https://developer.salesforce.com/docs/commerce/storefront-next) project — catching the common mistakes that cause SCAPI 401s, 400s, and silent misconfiguration.

## What it checks

**Required variables** — fails if missing, empty, or commented out:

- `PUBLIC__app__commerce__api__clientId`
- `PUBLIC__app__commerce__api__organizationId`
- `PUBLIC__app__commerce__api__shortCode`
- `COMMERCE_API_SLAS_SECRET` (ships commented-out in `.env.default` — most common miss)
- `PUBLIC__app__defaultSiteId`
- `PUBLIC__app__commerce__sites`

**Placeholder detection** — fails if `.env.default` demo values were never replaced:

- `clientId` still `c9c45bfd-0ed3-4aa2-9971-40f88962b836` (the `zzrf_001` demo client)
- `organizationId` still `f_ecom_zzrf_001`
- `MRT_PROJECT` still `my-project-slug`

**Format**:

- `clientId` is a UUID
- `organizationId` matches `f_ecom_<tenant>_<num>`
- `shortCode` is 8 alphanumeric chars
- `PUBLIC__app__commerce__sites` parses as JSON

**Consistency**:

- `defaultSiteId` matches `sites[0].id` exactly (case-sensitive — `marketstreet` ≠ `MarketStreet`)
- Each site's `defaultLocale` appears in `supportedLocales[].id`
- Each site's `defaultCurrency` appears in `supportedCurrencies`
- Every `supportedLocale.preferredCurrency` appears in `supportedCurrencies`

**Live SLAS auth check** — issues a guest-token request against SLAS using your configured credentials and reports whether they actually authenticate. Catches revoked secrets and wrong org/shortCode pairs that static analysis can't see.

**Auto-fix** — for the safe class of issues (commented-out secret line, case-only mismatches, placeholder `MRT_PROJECT`), the command offers to apply the fix interactively.

## Install

Copy the command file into your personal Claude Code commands directory:

```bash
mkdir -p ~/.claude/commands
curl -fsSL https://raw.githubusercontent.com/lukejohnson-sf/sfnext-doctor/main/commands/sfnext-doctor.md \
  -o ~/.claude/commands/sfnext-doctor.md
```

Or clone and symlink:

```bash
git clone https://github.com/lukejohnson-sf/sfnext-doctor.git
ln -s "$(pwd)/sfnext-doctor/commands/sfnext-doctor.md" ~/.claude/commands/sfnext-doctor.md
```

## Usage

From the root of any Storefront Next project:

```
/sfnext-doctor
```

Claude reads `.env`, runs the checks, calls SLAS, and reports findings as `[FAIL] / [WARN] / [PASS]`. If anything is auto-fixable, it asks before applying.

## Why this exists

Standing up a fresh Storefront Next project against a real sandbox repeatedly hits the same handful of issues:

- The `COMMERCE_API_SLAS_SECRET` line ships commented-out, so dev servers fail with 401s on first run
- `defaultSiteId` is case-sensitive and most BM site IDs are mixed-case (`MarketStreet`, `RefArchGlobal`)
- A `defaultLocale` not in `supportedLocales` causes 400s on category SCAPI endpoints, with errors that don't point at the misconfiguration
- SLAS secrets get rotated in shared sandboxes, so the same `.env` that worked yesterday silently breaks
- The `.env.default` demo values look authentic enough to be left in place

The doctor encodes the runbook as a single command instead of as tribal knowledge.

## License

MIT — see [LICENSE](LICENSE).
