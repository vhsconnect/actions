# Reusable GitHub Actions for vhsconnect repos

Currently one workflow: [`bump-version.yml`](.github/workflows/bump-version.yml) — bumps the
patch segment of a semver string found in version files and pushes straight to master.
Pushing works because the `bump-bot` GitHub App is a bypass actor on the master rulesets.

## One-time setup (done once, in the browser)

1. **Create the app** — Settings → Developer settings → GitHub Apps → *New GitHub App*
   - name: `bump-bot`
   - webhook: **off**
   - permissions: **Contents → Read and write** (Metadata is auto-granted)
   - installable: **Only on this account**
   - generate a **private key**, note the **App ID** (Settings page of the app)
2. **Install the app** on the repos it should bump (add more later via
   Settings → Applications → bump-bot → Configure → *Only select repositories*)

## Onboard a repo

Two steps per repo:

```bash
# 1. secrets (needs APP_ID and the downloaded .pem)
gh secret set BUMP_APP_ID --repo vhsconnect/<repo> --body "$APP_ID"
gh secret set BUMP_APP_KEY --repo vhsconnect/<repo> < bump-bot.*.pem

# 2. caller workflow: copy templates/bump-version.yml into
#    .github/workflows/bump-version.yml and set version_files for that repo
```

Bulk-seed secrets for every repo you own:

```bash
for r in $(gh repo list vhsconnect --limit 100 --json name -q '.[].name'); do
  gh secret set BUMP_APP_ID --repo "vhsconnect/$r" --body "$APP_ID"
  gh secret set BUMP_APP_KEY --repo "vhsconnect/$r" < bump-bot.*.pem
done
```

## Ruleset bypass

Each repo whose master is protected by a ruleset ("changes must be made through a pull
request") needs `bump-bot` as a bypass actor, or the bot's push is rejected (GH013):

- UI: repo → Settings → Rules → Rulesets → *edit ruleset* → Bypass list →
  Add bypass → **Integration** → `bump-bot` → mode **Always**
- API (needs admin token; PUT is a full replacement — GET, modify, PUT):

```bash
APP_ID=$(gh api /apps/bump-bot --jq .id)
gh api repos/vhsconnect/<repo>/rules/rulesets --jq '.[] | {id, name}'
# then PUT with bypass_actors:
#   [{ "actor_id": $APP_ID, "actor_type": "Integration", "bypass_mode": "always" }]
```

## Using the workflow in a repo

```yaml
name: Bump patch version

on:
  push:
    branches: [master]

jobs:
  bump-patch:
    uses: vhsconnect/actions/.github/workflows/bump-version.yml@v1
    with:
      version_files: "path/to/version.fnl path/to/version.lua"
    secrets: inherit
```

- `version_files`: files holding the version to bump; the **first** semver match across
  them (in the order given) is the source of truth, and the first occurrence in each
  file is replaced.
- `bot_login`: override if you named the app differently; bump commits are authored as
  this name and runs triggered by such commits are skipped.
- `@v1`: callers pin to the major tag; move the tag on deliberate changes.
