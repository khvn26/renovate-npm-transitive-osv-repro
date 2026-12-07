# npm transitive OSV remediation — repro

Minimal reproduction for [renovatebot/renovate#47832](https://github.com/renovatebot/renovate/pull/47832) — surface `package-lock.json` transitive deps for security updates (closes [#46379](https://github.com/renovatebot/renovate/issues/46379)).

## Scenario

- `package.json` declares four direct dependencies, none of which has a known advisory: `chokidar`, `make-dir`, `node-abi` and `normalize-package-data`.
- `package-lock.json` (`lockfileVersion: 3`) carries vulnerable versions of two packages which are **not** declared — they exist only in the lock file:
  - `braces` 3.0.2 (via `chokidar`, which allows `~3.0.2`) — [GHSA-grv7-fg5c-xmjg](https://github.com/advisories/GHSA-grv7-fg5c-xmjg), fixed in 3.0.3.
  - `semver`, locked three times: 7.5.1 (via `node-abi`), 6.3.0 (via `make-dir`) and 5.7.1 (via `normalize-package-data`) — [GHSA-c2qf-rxjj-qqgw](https://github.com/advisories/GHSA-c2qf-rxjj-qqgw), fixed in 7.5.2, 6.3.1 and 5.7.2.
- Every fix is within the range its parent declares, so each can be remediated by changing `package-lock.json` alone.
- `service/` is a separate project, with its own lock file, which **declares** `semver` (`^7.5.0`, locked at 7.5.1). It shows that the vulnerability rule for a declared version does not leak onto the lock file only copies of the same package — see [below](#declared-and-lock-file-only-copies-of-the-same-package).

Without the PR, Renovate's npm manager only extracts declared dependencies, so neither advisory is acted on.

`renovate.json`:

```json
{
  "extends": ["security:only-security-updates"],
  "enabledManagers": ["npm"]
}
```

## Reproduce

```bash
# from a checkout of the PR branch
LOG_LEVEL=debug node lib/renovate.ts --platform=github --token="$GITHUB_TOKEN" khvn26/renovate-npm-transitive-osv-repro
```

## Result

Running the PR branch against this repo produces two security PRs, which change lock files only:

- **[#1 — Update dependency braces to v3.0.3 [SECURITY]](https://github.com/khvn26/renovate-npm-transitive-osv-repro/pull/1)** — `braces` 3.0.2 → 3.0.3.
- **[#2 — Update dependency semver [SECURITY]](https://github.com/khvn26/renovate-npm-transitive-osv-repro/pull/2)** — one row per locked version, each with its own fix: 5.7.1 → 5.7.2, 6.3.0 → 6.3.1, 7.5.1 → 7.5.2. It also updates the declared `semver` in `service/package-lock.json`, 7.5.1 → 7.5.2, as Renovate groups updates of a package into one branch.

The PRs were last updated by #47832 (`61cd3e3`) with [renovatebot/renovate#48653](https://github.com/renovatebot/renovate/pull/48653) (`933166d`) applied. Without #48653, every `semver` row proposes 7.5.2.

```
DEBUG: Vulnerability GHSA-c2qf-rxjj-qqgw affects semver 5.7.1
DEBUG: Vulnerability GHSA-c2qf-rxjj-qqgw affects semver 6.3.0
DEBUG: Vulnerability GHSA-c2qf-rxjj-qqgw affects semver 7.5.1
DEBUG: Vulnerability GHSA-grv7-fg5c-xmjg affects braces 3.0.2
DEBUG: 4 flattened updates found: braces, semver, semver, semver
DEBUG: Executing command npm update --package-lock-only --no-audit --ignore-scripts braces
DEBUG: Executing command npm update --package-lock-only --no-audit --ignore-scripts semver
```

`npm update` takes no version, so each locked version moves to the newest release its dependents allow. Where that differs from the PR, Renovate says so in an artifact notice comment, as on #2:

> Transitive dependencies are updated with `npm update`, within the ranges the packages which depend on them allow:
>
> - `semver` is now locked at `5.7.3`, `6.3.2` and `7.8.6`, the newest versions the packages which depend on it allow.

On each branch, `npm ci` and `npm ls --all` succeed, and `npm audit` no longer reports the remediated package.

The Dependency Dashboard listed the transitive deps as `Updates: undefined`, which [renovatebot/renovate#47833](https://github.com/renovatebot/renovate/pull/47833) fixed.

## Declared and lock file only copies of the same package

Renovate creates one vulnerability rule per affected version, in the order the dependencies are extracted, and when several rules match a dependency, the last one wins. `service/package.json` is extracted after the root `package.json`, so the rule for its declared `semver` 7.5.1 is created after the rules for the lock file only copies in the root lock file.

Proposed `semver` updates, from a `--platform=local --dry-run=lookup` run of #47832 with and without [renovatebot/renovate#48653](https://github.com/renovatebot/renovate/pull/48653):

| `semver` | #47832 | + #48653 `eff8cf6` | + #48653 `933166d` |
|---|---|---|---|
| root, lock file only, 5.7.1 | 7.5.2 | 7.5.2 | 5.7.2 |
| root, lock file only, 6.3.0 | 7.5.2 | 7.5.2 | 6.3.1 |
| root, lock file only, 7.5.1 | 7.5.2 | 7.5.2 | 7.5.2 |
| `service/`, declared `^7.5.0`, 7.5.1 | 7.5.2 | 7.5.2 | 7.5.2 |

- **#47832 alone:** every rule matches every lock file only copy, so they all take the fix of the last rule, 7.5.2.
- **+ `eff8cf6`:** the rules for lock file only copies match their own version only, but the rule for the declared 7.5.1 still matches every lock file only copy, and is applied last.
- **+ `933166d`:** every rule matches its own version only, so each copy takes its own fix.
