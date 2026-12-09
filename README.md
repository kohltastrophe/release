<div align="right">
<a href="https://github.com/kohltastrophe/release/releases"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-download-dark.svg"><img alt="Download" src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-download.svg"></picture></a>
<a href="https://discord.gg/kohl"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-discord-dark.svg"><img alt="Discord" src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-discord.svg"></picture></a>
</div>

# release

[![CI](https://img.shields.io/github/actions/workflow/status/kohltastrophe/release/self-release.yml?style=for-the-badge)](https://github.com/kohltastrophe/release/actions/workflows/self-release.yml) [![License](https://img.shields.io/github/license/kohltastrophe/release?style=for-the-badge)](LICENSE.md) [![GitHub Release](https://img.shields.io/github/v/release/kohltastrophe/release?style=for-the-badge)](https://github.com/kohltastrophe/release/releases)

Zero-dependency `node24` GitHub Action, reusable workflow suite, and CLI that validates Conventional Commits, maintains a standing `chore: release X.Y.Z` pull request, formats [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) release notes, and publishes GitHub Releases, npm OIDC packages, and Roblox/Luau packages (Rojo, Wally, Pesde, Creator Store). It detects and bumps version files across ecosystems (`package.json`, `package-lock.json`, `Cargo.toml`, `Cargo.lock`, `pyproject.toml`, `wally.toml`, `pesde.toml`, `rotriever.toml`, `VERSION.txt`, generic `.json` manifests, Python `__version__`, and custom `[release]` / `[tool.release]` / `package.json` config).

- **Zero setup boilerplate:** Runs natively on GitHub's `node24` runtime with no `setup-node` step, unshallows default `actions/checkout` clones automatically, and reads `workflow_dispatch` `inputs.dry_run` without YAML expressions.
- **With or without `CHANGELOG.md`:** Stamps and validates `CHANGELOG.md` when present, or renders Keep a Changelog sections (`### Added`, `### Changed`, `### Fixed`) directly into the Release PR body and `release-notes.md`.
- **Linked notes & contributors:** Links bullets to pull requests (`([#123](.../pull/123))`) or commits (`([a1b2c3d](.../commit/...))`), prefixes breaking changes with `**Breaking:**`, and appends GitHub's `### New Contributors` and `**Full Changelog**` footer.
- **Built-in asset & checksum publishing:** Expands `{version}` / `{tag}` placeholders and globs in `files`, generates or verifies `SHA256SUMS` (`checksums: true`), writes a release summary to `$GITHUB_STEP_SUMMARY`, and maintains floating `vN` major tags (`major-tag: true`).

## Quick Start

### Reusable workflows (recommended)

Call one of three SHA-pinned reusable workflows to avoid duplicating checkout, test, publish, and GitHub App token setup across repositories:

- `kohltastrophe/release/.github/workflows/release.yml@v1` for GitHub Releases, optional `test-command`, `wait-for-ci`, and pre-built `artifact-name` uploads.
- `kohltastrophe/release/.github/workflows/npm.yml@v1` for idempotent npm OIDC Trusted Publishing (`npm stage publish` by default, or `staged: false`) from source or a pre-packed `.tgz` artifact.
- `kohltastrophe/release/.github/workflows/roblox.yml@v1` for Rojo `.rbxm` builds, Wally (`wally: true`), Pesde (`pesde: true`), and Roblox Creator Store Open Cloud uploads (`model-asset-id`).

```yaml
# Core GitHub Release caller (.github/workflows/release.yml)
name: Release

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, edited, synchronize, reopened]
  workflow_dispatch:
    inputs:
      dry_run:
        description: Validate state and preview release notes only
        type: boolean
        default: true

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.sha }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  actions: read
  contents: write
  pull-requests: write

jobs:
  release:
    uses: kohltastrophe/release/.github/workflows/release.yml@v1
    with:
      test-command: npm test
      publish: true
      major-tag: true
    secrets: inherit
```

```yaml
# Roblox & Luau caller (Rojo + Wally + Pesde + Creator Store)
jobs:
  release:
    uses: kohltastrophe/release/.github/workflows/roblox.yml@v1
    with:
      wait-for-ci: ci.yml
      environment: release
      rojo-project: default.project.json
      rojo-output: MyLib.rbxm
      wally: true
      pesde: true
      model-project: .github/model.project.json
      model-output: MyLib-Model.rbxm
      model-asset-id: "1234567890"
    secrets: inherit
```

```yaml
# npm OIDC caller (requires id-token: write on the caller workflow)
jobs:
  publish:
    uses: kohltastrophe/release/.github/workflows/npm.yml@v1
    permissions:
      actions: read
      contents: write
      pull-requests: write
      id-token: write
    with:
      install-command: npm install --ignore-scripts --no-audit --no-fund
      access: public
```

All three reusable workflows accept optional `APP_ID` and `APP_PRIVATE_KEY` secrets to mint a GitHub App token (so PR checks trigger on Release PRs), falling back to `github.token` when omitted. Repositories owned by `kohltastrophe` can pass `secrets: inherit`; repositories in other organizations pass explicit `secrets:` entries (`APP_ID`, `APP_PRIVATE_KEY`, `WALLY_AUTH_TOKEN`, `PESDE_AUTH_TOKEN`, `MODEL_TOKEN`).

For `npm.yml@v1`, register the caller workflow filename (such as `release.yml`) and matching `environment` on npmjs.com. For `roblox.yml@v1`, `CompeyDev/setup-rokit` runs when `rokit.toml` is present (pinning Rokit `v1.2.0` by default via `rokit-version`), and `pesde-pkg/setup` installs Pesde automatically if `rokit.toml` does not pin it (so pure Luau/Pesde packages without `rokit.toml` work directly). Set `wally-package: true` to enforce the 2 MiB Wally archive limit and optionally attach the `.zip` (`wally-package-output`), pass `pre-build-command` or `post-build-command` for dependency staging or archive augmentation, pass `pesde-command` for custom multi-target staging scripts (called with `--publish` on release), pass `dist-branch` and `dist-paths` to maintain an orphan vendor branch, pass `artifact-name` to upload `dist/` on dry runs and releases, or pass `model-uploads` (`ASSET_ID=PATH` per line) when updating multiple Creator Store models. Missing registry or Creator Store tokens log a notice and skip that publish step instead of failing the GitHub Release. Dry runs execute build hooks, Rojo builds, Wally archive verification, Pesde validation, checksums, and artifact uploads without publishing.

### Single-job workflow (direct action)

```yaml
name: Release

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, edited, synchronize, reopened]
  workflow_dispatch:
    inputs:
      dry_run:
        description: Validate state and preview release notes only
        type: boolean
        default: true

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.sha }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: kohltastrophe/release@v1
        with:
          publish: true
          major-tag: true
```

### Building assets & waiting on `ci.yml`

When a separate `ci.yml` workflow validates PRs (`mode: check`) and tests pushes to `main`, gate the release job on `wait-for-ci: ci.yml`. Build artifacts whenever `should_build == 'true'` (which covers both real releases and `workflow_dispatch` dry runs), then publish with `mode: publish`.

```yaml
# In ci.yml — key concurrency by PR number or commit SHA so pushes to main never cancel each other:
# concurrency:
#   group: ci-${{ github.event.pull_request.number || github.sha }}
#   cancel-in-progress: true

steps:
  - uses: actions/checkout@v6

  - id: release
    uses: kohltastrophe/release@v1
    with:
      wait-for-ci: ci.yml

  - name: Build release assets
    if: steps.release.outputs.should_build == 'true'
    run: ./scripts/build-dist.sh "${{ steps.release.outputs.version }}"

  - name: Publish GitHub Release
    if: steps.release.outputs.should_build == 'true'
    uses: kohltastrophe/release@v1
    with:
      mode: publish
      title: My Package {version}
      checksums: true
      files: |
        dist/my-package-{version}-*
```

When `mode: publish` runs during a dry run, it verifies that every path or glob in `files` resolves, writes and verifies `SHA256SUMS`, and previews the release notes and digests in `$GITHUB_STEP_SUMMARY` without creating a tag or GitHub Release.

## Conventional Commit Mapping

| Commit Header | Section | Bump (`0.y.z`) | Bump (`>=1.0.0`) |
| :--- | :--- | :--- | :--- |
| `feat: <subject>` | `### Added` | `minor` | `minor` |
| `feat!: <subject>` | `### Changed` | `minor` | `major` |
| `perf: <subject>` | `### Changed` | `patch` | `patch` |
| `refactor!: <subject>` | `### Changed` | `patch` | `major` |
| `fix!: <subject>` | `### Changed` | `patch` | `major` |
| `fix: <subject>` | `### Fixed` | `patch` | `patch` |
| `security: <subject>` | `### Fixed` | `patch` | `patch` |
| `refactor:`, `docs:`, `test:`, `build:`, `ci:`, `chore:`, `revert:` | *(Unlisted)* | None | None |

Commits carrying a `BREAKING CHANGE: <description>` footer map to `### Changed` and follow the same SemVer bump rules as `!:` headers (`minor` for `feat` in `0.y.z`, `patch` for other types in `0.y.z`, and `major` in `>=1.0.0`).

## Action Reference

### Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `mode` | `auto` | Operation mode: `auto` (`check` on PRs, Release PR or Release on `push`/`workflow_dispatch`), `check`, `pr`, `release`, or `publish`. |
| `token` | `${{ github.token }}` | GitHub token for opening Release PRs and publishing releases. |
| `working-directory` | `.` | Repository root directory. |
| `pr-title` | `${{ github.event.pull_request.title }}` | Pull request title to validate in `check` mode. |
| `repo-url` | `""` | Repository URL override for `CHANGELOG.md` release tag links. |
| `version-files` | `""` | Additional version files (`path` or `path:pattern` per line) to validate and bump. |
| `tag-prefix` | `""` | Git tag prefix before SemVer versions (overrides `[release].prefix`; defaults to `"v"`). |
| `dry-run` | `""` | Validate state and preview release notes without pushing branches, opening PRs, or publishing. Auto-reads `workflow_dispatch` `inputs.dry_run` when omitted. |
| `wait-for-ci` | `""` | Comma or newline-separated CI workflow filenames (e.g. `ci.yml`) to wait for on `$GITHUB_SHA` before releasing (`success`, `neutral`, and `skipped` pass). |
| `wait-timeout` | `"30"` | Maximum minutes to wait for CI workflows to complete. |
| `publish` | `"false"` | Create or update the GitHub Release when releasing (implied in `mode: publish`). |
| `title` | `{tag}` | GitHub Release title template (`{version}` and `{tag}` are interpolated). |
| `files` | `""` | Newline or comma-separated asset paths, `*` / `**` globs, or directories to attach (`{version}` and `{tag}` are interpolated; any `SHA256SUMS` file is verified before upload). |
| `checksums` | `""` | Generate and attach `SHA256SUMS` from `files` (`"true"` writes to the common asset directory or repo root; pass a path like `dist/SHA256SUMS` for an explicit location). |
| `major-tag` | `"false"` | Update and push the floating major tag (`vN`) on stable releases when no newer stable `N.x.y` tag exists. |

### Outputs

| Output | Description |
| :--- | :--- |
| `should_release` | `"true"` when the current commit or tag should publish a release. |
| `should_build` | `"true"` when release artifacts should be built (`should_release == 'true' \|\| dry_run == 'true'`). |
| `dry_run` | `"true"` when running in dry-run mode. |
| `version` | Resolved SemVer version without the tag prefix. |
| `tag` | Resolved Git tag (e.g. `v1.2.0`). |
| `prerelease` | `"true"` when `version` carries a SemVer prerelease suffix. |
| `notes_file` | Path to the generated `release-notes.md` file when release notes are written. |
| `release_url` | HTML URL of the created or updated GitHub Release when published. |
| `pr_url` | HTML URL of the created or updated Release PR when opened or edited. |
| `pr_number` | Pull request number of the created or updated Release PR. |

## Configuration (`[release]`, `[tool.release]`, and `package.json`)

Configure tag prefixes, secondary version files, or released dependency checks in any root `*.toml` (`[release]`), in PEP 518 `pyproject.toml` (`[tool.release]`), or in root `package.json` (`"release"`):

```toml
# Any root *.toml (use [tool.release] inside pyproject.toml)
[release]
prefix = "v"
versions = [
  { file = "src/init.luau", pattern = 'VERSION = "([^"]+)"' },
  { file = "plugin.json" },
  { file = "my_pkg/__init__.py" },
  { file = "compiler/Cargo.lock", key = "package", where = { name = "my-cli" }, field = "version" },
]
released = [
  { file = "wally.toml", key = "dependencies.Flux", pattern = "^kohltastrophe/flux@(.+)$" },
]
```

```json
{
  "release": {
    "versions": ["plugin.json"]
  }
}
```

- `prefix`: Git tag prefix before SemVer versions (defaults to `"v"`).
- `versions`: Validated against the primary manifest version in `--check` and updated on version bumps. Generic `.json` files update their root `"version"` field without a regex, `.py` files match `VERSION` or `__version__`, and custom entries replace capture group `1` in `pattern`. Root `package-lock.json` and root `Cargo.lock` local package entries sync automatically when paired with a versioned root `package.json` or `Cargo.toml`.
- `released`: Verified to be non-prerelease SemVer strings in `--check` without being modified on version bumps.

## CLI Usage

```bash
release [patch|minor|major|x.y.z]           # Bump manifest files (and CHANGELOG.md if present)
release --check [range]                     # Validate Conventional Commits and manifest/changelog state
release --notes [x.y.z]                     # Print Keep a Changelog release notes to stdout
release --pr [--dry-run]                    # Open or update the standing `chore: release X.Y.Z` PR
release --publish [x.y.z] [--checksums]     # Create or update the GitHub Release
```

## Sponsors

`release` is free and [MIT-licensed](LICENSE.md). If `release` is useful to you or your team, you can support its development through [GitHub Sponsors](https://github.com/sponsors/kohltastrophe) or [Ko-fi](https://ko-fi.com/kohltastrophe).

<p align="center">
  <a href="https://github.com/sponsors/kohltastrophe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-github-dark.svg" /><img src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-github-light.svg" alt="GitHub Sponsors" width="390" /></picture></a><a href="https://ko-fi.com/kohltastrophe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-kofi-dark.svg" /><img src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-kofi-light.svg" alt="Ko-fi" width="390" /></picture></a>
</p>

<p align="center">
  <a href="https://kohltastrophe.github.io/kohltastrophe/sponsors.svg"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsors-dark.svg" /><img src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsors-light.svg" alt="Sponsors" /></picture></a>
</p>
