# ci-workflows

Reusable GitHub Actions workflows (`on: workflow_call`) used across my repositories, so the same CI is not
copied into every repo.

| Workflow | What it does | Needs from the caller |
| --- | --- | --- |
| [`dependabot-automerge.yml`](.github/workflows/dependabot-automerge.yml) | Merges Dependabot PRs once all other workflow runs on the PR are green (Actions updates always, npm/bun only without a major bump, everything else is left for review) | trigger `pull_request`; permissions `contents: write`, `pull-requests: write`, `actions: read` |
| [`lint-workflows.yml`](.github/workflows/lint-workflows.yml) | Runs [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://docs.zizmor.sh) (security audit) on `.github/workflows` | `contents: read` |
| [`links.yml`](.github/workflows/links.yml) | Link check with [lychee](https://github.com/lycheeverse/lychee-action); offline check of local links by default | `contents: read` |
| [`dependency-review.yml`](.github/workflows/dependency-review.yml) | Fails a PR that adds a dependency with a known high or critical vulnerability (licences are not checked) | trigger `pull_request`; `contents: read`; dependency graph enabled in the repo |
| [`osv-scanner.yml`](.github/workflows/osv-scanner.yml) | [OSV-Scanner](https://github.com/google/osv-scanner-action) on lockfiles: PRs fail only on new vulnerabilities, scheduled/push runs only report | `actions: read`, `contents: read`, `security-events: write` |
| [`android-release.yml`](.github/workflows/android-release.yml) | Builds, signs and publishes an Android app as a GitHub release for its in-app updates; refuses a release without a list of changes, with a lower version or with a different signing key | trigger `workflow_dispatch`; `contents: write`; four signing secrets; `CHANGELOG.md` |

All `uses:` inside these workflows are pinned to full commit SHAs (or an image digest), and every workflow
asks for the minimum permissions. A called workflow can never have more permissions than its caller, so the
caller declares them as shown below.

Reference a workflow by a full commit SHA with the tag in a comment (Dependabot keeps both up to date):
`uses: pi0trdotsys/ci-workflows/.github/workflows/<file>@<full sha> # v1.1.0`. The moving `v1` tag also works if
you prefer to follow it.

## dependabot-automerge

```yaml
name: Dependabot auto-merge
on: pull_request
permissions:
  contents: write
  pull-requests: write
  actions: read
jobs:
  automerge:
    uses: pi0trdotsys/ci-workflows/.github/workflows/dependabot-automerge.yml@<full sha> # v1
```

Inputs: `merge-method` (`squash` by default, or `merge` / `rebase`), `max-polls` (default `160`, 30 s apart).
Use the plain `pull_request` event: `pull_request_target` is restricted on public repositories.

## android-release

```yaml
name: Release
on: workflow_dispatch
permissions: {}
jobs:
  release:
    permissions:
      contents: write
    uses: pi0trdotsys/ci-workflows/.github/workflows/android-release.yml@<full sha> # v1
    with:
      name: my-app
      # Capacitor apps only: builds the web part first
      web-build: bun install --frozen-lockfile && bun run build && bunx cap sync android
    secrets:
      keystore: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      keystore-password: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      key-alias: ${{ secrets.ANDROID_KEY_ALIAS }}
      key-password: ${{ secrets.ANDROID_KEY_PASSWORD }}
```

To publish a version: raise `versionName` and `versionCode`, add a `## <version>` section with the changes to
`CHANGELOG.md`, merge, and start the workflow. The section becomes the description of the release, which the app
shows to the user before it updates. The APK does not have to be signed by Gradle; the workflow signs it in a
separate job, so the build never sees the key.

Inputs: `name` (required), `working-directory` (`android`), `web-build`, `gradle-tasks`, `apk`, `java-version`
(`21`), `changelog` (`CHANGELOG.md`), `allow-new-key` (`false`).

## lint-workflows

```yaml
name: Lint workflows
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  actionlint:
    uses: pi0trdotsys/ci-workflows/.github/workflows/lint-workflows.yml@<full sha> # v1
```

Two jobs, `actionlint` and `zizmor`. Inputs: `args` (extra actionlint arguments, empty by default), `zizmor`
(`true` by default, `false` skips that job), `zizmor-min-severity` (`medium` by default; `low` also reports
style hints such as `self-repository`).

zizmor runs with the default read-only token (online audits such as impostor commits and known-vulnerable
actions included) and reports as plain text plus PR annotations. There is no SARIF upload to code scanning,
because that needs `security-events: write` in the caller; add it yourself if you want it. Only workflows are
collected, not `dependabot.yml`. Known and accepted findings go into `.github/zizmor.yml` in the calling repo,
each with a comment saying why, for example:

```yaml
rules:
  cache-poisoning:
    ignore:
      - release.yml:42:9 # release build may read the build cache; only runs on tags, no cache is ever written from PRs
```

## links

```yaml
name: Links
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  links:
    uses: pi0trdotsys/ci-workflows/.github/workflows/links.yml@<full sha> # v1
    # with:
    #   args: --no-progress --max-retries 2 --accept 200,204,429 README.md   # also check external URLs
```

Inputs: `args` (lychee arguments, default `--offline --no-progress '**/*.html' '**/*.md'`; `--root-dir` is added
for you), `fail` (default `true`).

## dependency-review

```yaml
name: Dependency review
on: pull_request
permissions:
  contents: read
jobs:
  dependency-review:
    uses: pi0trdotsys/ci-workflows/.github/workflows/dependency-review.yml@<full sha> # v1
```

Input: `fail-on-severity` (`high` by default). No PR comment is written, the result is in the job summary.

## osv-scanner

```yaml
name: OSV-Scanner
on:
  pull_request:
  schedule:
    - cron: "23 5 * * 1"
permissions:
  actions: read
  contents: read
  security-events: write
jobs:
  osv-scanner:
    uses: pi0trdotsys/ci-workflows/.github/workflows/osv-scanner.yml@<full sha> # v1
```

On `pull_request` only vulnerabilities that the PR introduces fail the run; on every other event it is a full
scan that uploads the findings to code scanning and never fails. Input: `scan-args` (default `-r ./`).

## Releases and versions

Versions are cut by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org) on `main`:

1. Merge changes with a Conventional Commits title (squash merges use the PR title): `feat:` bumps the minor
   version, `fix:` the patch version, `feat!:` or a `BREAKING CHANGE:` footer the major version. `ci:`,
   `docs:` and `chore:` do not release anything.
2. release-please keeps one open PR named `chore(main): release X.Y.Z` with the changelog. To cut the version,
   merge that PR.
3. Merging creates the tag `vX.Y.Z` and the GitHub release, and the workflow then moves the major tag (`v1`)
   to the same commit.

Rule: a breaking change to inputs, required permissions or job names must be released as a new major version
(`feat!:` or a `BREAKING CHANGE:` footer), never inside `v1`, so callers pinned to `v1.x` keep working until they choose to move.
The `PR title` check enforces the Conventional Commits title that this depends on.

If the release PR shows no checks (a PR created with the default token starts no workflows, and the
`trigger-checks` job normally starts them for it), run them by hand on the release branch:

```sh
gh workflow run ci.yml --ref release-please--branches--main
gh workflow run codeql.yml --ref release-please--branches--main
```

or use "Run workflow" on the CI and CodeQL pages in the Actions tab, choosing that branch. The check names are
the same as on a normal PR, so branch protection accepts them.

### How callers pin

Pin a full commit SHA and keep the version in a comment:

```yaml
uses: pi0trdotsys/ci-workflows/.github/workflows/lint-workflows.yml@<full sha> # v1.1.0
```

### How the update arrives

Callers have the `github-actions` ecosystem in `.github/dependabot.yml`. When a new `vX.Y.Z` tag appears,
Dependabot opens a PR that changes the SHA and the version comment together (usually inside its `actions`
group), the caller's own checks run on it, and `dependabot-automerge.yml` merges it once they are green.
The moving `v1` tag is only for callers that deliberately follow it instead of pinning a SHA.

## Why there is no Android test workflow

The Gradle jobs that test pull requests in my Android repos differ too much (variants, SDK/NDK setup, emulator
tests), so a generic one would just be a thin wrapper nobody benefits from. Publishing is the same everywhere, so
that part is shared: see [android-release](#android-release).

## License

[MIT](LICENSE)
