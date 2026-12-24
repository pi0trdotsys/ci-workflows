# Releasing a new version

🇬🇧 English · [🇵🇱 Polski](releasing.pl.md) · [← back to the README](../README.md)

Versions are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org) on `main`:

1. Merge changes with a Conventional Commits title. A squash merge uses the title of the pull request, and the `PR title` check enforces the format.
2. release-please keeps one open pull request named `chore(main): release X.Y.Z` with the list of changes. Merge it to publish the version.
3. The merge creates the tag `vX.Y.Z` and the GitHub release, and then moves the major tag (`v1`) to the same commit.

| Title | Effect |
|---|---|
| `feat: …` | new minor version |
| `fix: …` | new patch version |
| `feat!: …` or a `BREAKING CHANGE:` footer | new major version |
| `ci: …`, `docs: …`, `chore: …` | nothing is released |

A change that breaks inputs, required permissions or job names has to be released as a new major version, never inside `v1`. Callers
pinned to `v1.x` then keep working until they choose to move.

## The release pull request shows no checks

Pull requests created with the default token do not start any workflows. The `trigger-checks` job normally starts them, but you can
also do it by hand on the release branch:

```bash
gh workflow run ci.yml --ref release-please--branches--main--components--ci-workflows
gh workflow run codeql.yml --ref release-please--branches--main--components--ci-workflows
```

"Run workflow" on the CI and CodeQL pages in the Actions tab does the same, if you choose that branch. The check names are the same as
on a normal pull request, so branch protection accepts them.
