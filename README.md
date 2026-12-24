<div align="center">

# ci-workflows

**Ready-made GitHub Actions checks that all my repositories share, so the same CI is not copied into each of them.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/ci-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/ci-workflows/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/pi0trdotsys/ci-workflows)](https://github.com/pi0trdotsys/ci-workflows/releases/latest)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-reusable_workflows-2088FF?logo=githubactions&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/ci-workflows)](LICENSE)

[**Workflows**](#workflows) · [Releases](https://github.com/pi0trdotsys/ci-workflows/releases) · [Report a problem](https://github.com/pi0trdotsys/ci-workflows/issues)

</div>

Every repository needs the same chores: checking its workflows and links, watching for vulnerable dependencies, merging safe
updates, publishing releases. Here each of them is written once as a reusable workflow (`on: workflow_call`), and a repository
calls it with a few lines. A fix made here reaches every repository as a small Dependabot update.

## Features

- **[dependabot-automerge](#dependabot-automerge)**: merges safe Dependabot updates once every other check is green.
- **[lint-workflows](#lint-workflows)**: finds mistakes and security problems in `.github/workflows`.
- **[links](#links)**: finds broken links in Markdown and HTML files.
- **[dependency-review](#dependency-review)**: stops a pull request that adds a dependency with a known serious vulnerability.
- **[osv-scanner](#osv-scanner)**: scans lockfiles for vulnerabilities; old ones are reported, only new ones block a pull request.
- **[android-release](#android-release)**: builds, signs and publishes an Android app, and refuses a release that phones would reject.
- **Pinned and careful**: every action inside is pinned to a full commit SHA (or an image digest), and every workflow asks for the minimum permissions.

## Getting started

### Install

Add a file to `.github/workflows/` in your repository. This one checks the workflows themselves:

```yaml
name: Lint workflows
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  lint:
    uses: pi0trdotsys/ci-workflows/.github/workflows/lint-workflows.yml@<full sha> # vX.Y.Z
```

Replace `<full sha>` and `vX.Y.Z` with the newest version. This command lists them:

```bash
git ls-remote https://github.com/pi0trdotsys/ci-workflows 'v*'
```

A full SHA cannot be moved to other code later, so it is the safe choice. The tag `v1` works too, if you prefer to follow
every new version without a pull request.

### Update

Turn on the `github-actions` ecosystem in `.github/dependabot.yml`. When a new `vX.Y.Z` tag appears, Dependabot opens a pull
request that changes the SHA and the version comment together, your own checks run on it, and
[dependabot-automerge](#dependabot-automerge) merges it once they are green.

## Workflows

A called workflow can never have more permissions than its caller, so the caller has to grant them as shown here.

| Workflow | When to run it | Permissions in the caller | Also needs |
|---|---|---|---|
| [dependabot-automerge](#dependabot-automerge) | `pull_request` | `contents: write`, `pull-requests: write`, `actions: read` | |
| [lint-workflows](#lint-workflows) | `push`, `pull_request` | `contents: read` | |
| [links](#links) | `push`, `pull_request` | `contents: read` | |
| [dependency-review](#dependency-review) | `pull_request` | `contents: read` | the dependency graph turned on in the repository |
| [osv-scanner](#osv-scanner) | `pull_request`, `schedule` | `actions: read`, `contents: read`, `security-events: write` | |
| [android-release](#android-release) | `workflow_dispatch` | `contents: write` | four signing secrets and a `CHANGELOG.md` |

### dependabot-automerge

[`dependabot-automerge.yml`](.github/workflows/dependabot-automerge.yml) merges a Dependabot pull request once all its other
workflow runs are green:

- **GitHub Actions updates**: always, major versions included
- **npm and bun updates**: only without a major version
- **everything else** (pip, Gradle, Docker and so on): left for you to review

If a check fails or does not finish in time, the pull request stays open. The job never checks out or runs code from the pull
request.

```yaml
name: Dependabot auto-merge
on: pull_request
permissions: {}
jobs:
  automerge:
    permissions:
      contents: write
      pull-requests: write
      actions: read
    uses: pi0trdotsys/ci-workflows/.github/workflows/dependabot-automerge.yml@<full sha> # vX.Y.Z
```

Use the plain `pull_request` event; `pull_request_target` is restricted on public repositories.

| Input | Default | Meaning |
|---|---|---|
| `merge-method` | `squash` | `squash`, `merge` or `rebase` |
| `max-polls` | `160` | how many times to look at the other runs, every 30 seconds |

### lint-workflows

[`lint-workflows.yml`](.github/workflows/lint-workflows.yml) checks `.github/workflows` in two separate jobs:
[actionlint](https://github.com/rhysd/actionlint) looks for mistakes in the syntax, expressions and scripts, and
[zizmor](https://docs.zizmor.sh) looks for security problems. The example is in [Install](#install).

| Input | Default | Meaning |
|---|---|---|
| `args` | empty | extra arguments for actionlint |
| `zizmor` | `true` | `false` skips the zizmor job |
| `zizmor-min-severity` | `medium` | the lowest level to report; `low` also reports style hints such as `self-repository` |

zizmor uses the default read-only token, its online audits (impostor commits, actions with known vulnerabilities) included, and
reports as plain text and as annotations on the pull request. It does not send results to code scanning, because that needs
`security-events: write` in the caller; add it yourself if you want it. Only workflows are checked, not `dependabot.yml`. Write
accepted findings into `.github/zizmor.yml` in your repository, each with a comment that says why:

```yaml
rules:
  cache-poisoning:
    ignore:
      - release.yml:42:9 # release build may read the build cache; only runs on tags, no cache is ever written from PRs
```

### links

[`links.yml`](.github/workflows/links.yml) checks links with [lychee](https://github.com/lycheeverse/lychee-action). By default it
works offline and checks only the links between files in the repository.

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
    uses: pi0trdotsys/ci-workflows/.github/workflows/links.yml@<full sha> # vX.Y.Z
    # with:
    #   args: --no-progress --max-retries 2 --accept 200,204,429 README.md   # also check external URLs
```

| Input | Default | Meaning |
|---|---|---|
| `args` | `--offline --no-progress '**/*.html' '**/*.md'` | arguments for lychee; `--root-dir` is added for you |
| `fail` | `true` | fail the job when a link is broken |

### dependency-review

[`dependency-review.yml`](.github/workflows/dependency-review.yml) fails a pull request that adds a dependency with a known
vulnerability of high or critical severity. It does not check licences and does not comment on the pull request; the result is in
the job summary.

```yaml
name: Dependency review
on: pull_request
permissions:
  contents: read
jobs:
  dependency-review:
    uses: pi0trdotsys/ci-workflows/.github/workflows/dependency-review.yml@<full sha> # vX.Y.Z
```

| Input | Default | Meaning |
|---|---|---|
| `fail-on-severity` | `high` | the lowest severity that fails the check: `low`, `moderate`, `high` or `critical` |

### osv-scanner

[`osv-scanner.yml`](.github/workflows/osv-scanner.yml) runs [OSV-Scanner](https://github.com/google/osv-scanner-action) on the
lockfiles. In a pull request it fails only on vulnerabilities that the pull request brings in. On any other event it scans
everything, sends the findings to code scanning and never fails, so older problems do not block anyone.

```yaml
name: OSV-Scanner
on:
  pull_request:
  schedule:
    - cron: "23 5 * * 1"
permissions:
  contents: read
jobs:
  osv-scanner:
    permissions:
      actions: read
      contents: read
      security-events: write
    uses: pi0trdotsys/ci-workflows/.github/workflows/osv-scanner.yml@<full sha> # vX.Y.Z
```

| Input | Default | Meaning |
|---|---|---|
| `scan-args` | `-r ./` | arguments for osv-scanner, one per line |

### android-release

[`android-release.yml`](.github/workflows/android-release.yml) builds an Android app, signs it and publishes it as a GitHub
release, ready for the app's own in-app updates. It is newer than v1.1.0. It refuses to publish when:

- `CHANGELOG.md` has no list of changes for this version
- the version is already published, or `versionCode` is not higher than in the previous release
- the signing key differs from the previous release, because phones would reject the update

```yaml
name: Release
on: workflow_dispatch
permissions: {}
jobs:
  release:
    permissions:
      contents: write
    uses: pi0trdotsys/ci-workflows/.github/workflows/android-release.yml@<full sha> # vX.Y.Z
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

To publish a version, raise `versionName` and `versionCode`, add a `## <version>` section with the changes to `CHANGELOG.md`, merge,
and start the workflow. That section becomes the description of the release, and the app shows it before it updates. Gradle does not
have to sign the APK: the workflow does it in a separate job, so the build never sees the key.

| Input | Default | Meaning |
|---|---|---|
| `name` | required | start of the APK file name, for example `push-pal` |
| `working-directory` | `android` | folder with `gradlew` |
| `web-build` | empty | command that builds the web part first; Bun is installed only when it is set |
| `gradle-tasks` | `:app:testDebugUnitTest :app:assembleRelease` | tasks that test the app and build the APK |
| `apk` | `app/build/outputs/apk/release/*.apk` | where the built APK is; it has to match exactly one file |
| `java-version` | `21` | Java version |
| `changelog` | `CHANGELOG.md` | file with the list of changes |
| `allow-new-key` | `false` | publish with a different signing key; everybody then has to uninstall the app once and loses its data |

There is no shared workflow that tests Android pull requests. The Gradle jobs in my Android repositories differ too much (variants,
SDK and NDK setup, emulator tests), so a common one would only be a thin wrapper. Publishing is the same everywhere, so that part is
shared.

## Tech stack

- **Platform**: GitHub Actions, reusable workflows
- **Checks**: actionlint, zizmor, lychee, dependency-review-action, OSV-Scanner
- **Android releases**: Gradle, `zipalign` and `apksigner`, GitHub CLI
- **Versions**: release-please; CodeQL scans this repository

## Development

This repository checks itself with its own files: [`ci.yml`](.github/workflows/ci.yml) calls `lint-workflows.yml`, and
[`dependency-checks.yml`](.github/workflows/dependency-checks.yml) calls `osv-scanner.yml` when a pull request changes it.
`dependency-review.yml` is not tested here, because the dependency graph is off in this repository.

New versions come from [release-please](https://github.com/googleapis/release-please), which reads the titles of merged pull
requests. [docs/releasing.md](docs/releasing.md) says which titles make a new version, what counts as a breaking change, and what to
do when the release pull request shows no checks.

## Project status

Active and used across my repositories. Within `v1` the inputs, permissions and job names stay compatible; a breaking change gets a
new major version.

## License

MIT, see [LICENSE](LICENSE).
