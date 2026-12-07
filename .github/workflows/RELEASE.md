# Release Process

Releases are made by two workflows that act as a GitHub App:

| Workflow | Trigger | What it does |
|---|---|---|
| `release.yml` | Run by hand with a version | Opens the version bump PR and enables auto-merge |
| `publish.yml` | Push to `main` that changes `tagger` | If the version has no tag yet: creates the tag and the GitHub release, then opens the formula PR with auto-merge |

A GitHub App token is used instead of `GITHUB_TOKEN` because PRs and tags created with `GITHUB_TOKEN` do not trigger workflows. `main` requires the `all-checks-passed` check, so the PRs must run CI, and `validate-tag.yml` must run on the tag. App tokens are short-lived and created in each run, so nothing needs to be renewed.

## Prerequisites

The repository needs:

- Variable `RELEASE_APP_CLIENT_ID`: the Client ID of the release GitHub App
- Secret `RELEASE_APP_PRIVATE_KEY`: a private key (`.pem`) of that App

The App must be installed on this repository with these repository permissions:

- **Contents**: Read and write
- **Pull requests**: Read and write
- **Workflows**: Read and write (needed to tag a release when the commits since the previous release change a workflow file)
- **Metadata**: Read-only (selected automatically)

## How to Release

1. Make sure all changes are merged to `main` and tests are passing.
2. Go to Actions → **Release** → Run workflow, and enter the version (e.g., `1.2.6`). It must follow `MAJOR.MINOR.PATCH` and must not exist as a tag yet. From the command line:

   ```bash
   gh workflow run release.yml --repo delphinus/homebrew-tagger -f version=1.2.6
   ```

3. Wait. The rest runs on its own:
   1. `release.yml` updates the version in `tagger`, `setup.py`, `man/tagger.1`, and `man/ja/tagger.1`, opens `release/vX.Y.Z`, and enables auto-merge.
   2. When CI passes, the PR is squash-merged.
   3. `publish.yml` creates the tag `vX.Y.Z` on the merge commit and the GitHub release with generated notes.
   4. It downloads the release tarball, computes its SHA256, updates `url` and `sha256` in `tagger.rb`, opens `formula/vX.Y.Z`, and enables auto-merge.
   5. When CI passes, the formula PR is squash-merged.

## Verify the Release

1. Check the release page: <https://github.com/delphinus/homebrew-tagger/releases>
2. Check that `tagger.rb` on `main` points to the new tag.
3. Optionally, install it:

   ```bash
   brew update && brew upgrade tagger
   tagger --version
   ```

## Version Numbering Guidelines

Follow [Semantic Versioning](https://semver.org/):

- **PATCH** (e.g., 1.2.5 → 1.2.6): Bug fixes, no new features
- **MINOR** (e.g., 1.2.6 → 1.3.0): New features, backward compatible
- **MAJOR** (e.g., 1.3.0 → 2.0.0): Breaking changes

## Troubleshooting

### "Create GitHub App token" fails

Check that `RELEASE_APP_CLIENT_ID` and `RELEASE_APP_PRIVATE_KEY` are set, that the key belongs to that App and has not been deleted, and that the App is still installed on this repository.

### A PR does not merge

Auto-merge waits for `all-checks-passed`. If CI fails, fix it on the PR branch; the PR merges once the checks pass.

### `publish.yml` did not run, or failed midway

It can be run by hand (Actions → **Publish** → Run workflow). It does nothing if the tag for the current version already exists. If it failed after creating the tag, finish the remaining steps by hand: create the release if missing, then update `tagger.rb` in a PR. Never delete or move a published tag; release a new version instead.
