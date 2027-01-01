# Team 401 Renovate configuration

Shared Renovate policy for Team 401 applications.

Team 401 repositories inherit this policy automatically through
`org-inherited-config.json`. Repositories outside the organization opt in with:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>team401/renovate-config"]
}
```

Repositories that promote changes through a `staging` branch also set:

```json
{
  "baseBranchPatterns": ["staging"]
}
```

## Policy

- Routine updates are scheduled daily during the 8 AM–noon window in
  `America/New_York`, allowing the hosted runner to process them around 9 AM.
- Minor, patch, pin, and digest updates are grouped by package ecosystem and
  automerged after their status checks pass.
- Major updates remain separate and require manual review.
- Security updates can run outside the weekly schedule and are not held by the
  normal three-day release delay.
- Lockfiles receive monthly maintenance updates and automerge after checks pass.
- Renovate performs PR-based automerge itself instead of enabling GitHub's
  platform automerge, so repositories without branch protection still wait for
  CI.
- A pull request with no passing status check remains open for manual review.
- Renovate rebases a pull request only when it has a conflict, which avoids a CI
  run on every open pull request after each merge. An update can therefore merge
  without a test run against the newest base branch.

Update `default.json` through a pull request to change the policy for every repository that extends this preset.

## Private packages

`@team401/*` packages come from GitHub Packages
(`https://npm.pkg.github.com`). The preset sets `npmrc` to that scope and sets
`npmrcMerge` to `false`, so Renovate ignores the repository `.npmrc`. That file
has `//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}` for CI, and the
placeholder is empty in Renovate's sandbox, which made lockfile updates fail
with 401.

Renovate authenticates with the GitHub App installation token, which has
`packages: read`. No secret is needed. If the organization ever moves the
packages, add a host rule for the new registry and keep the token in the Mend
app settings at developer.mend.io, never in this repository.
