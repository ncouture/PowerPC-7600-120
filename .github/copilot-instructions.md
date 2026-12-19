# Repository Instructions for ncouture/PowerPC-7600-120

## Architecture & Branch Topology
- **Repository default branch:** `main` (protected production branch). Only receives PRs from verified same-repo beta tag promotion branches (`promote/vX.Y.Z-beta.N`, via **Merge Commit** only — never squash), same-repo `devel` fallback promotions (via **Merge Commit**), and bot-authored `release-please--branches--main` release PRs.
- **Integration & beta release branch:** `devel`. All feature, fix, epic, and Dependabot branches MUST be cut from `devel` and merged into `devel` via Pull Request (explicitly set `--base devel` when opening PRs, since GitHub defaults to `main`).
- **`/github-epic` base-branch procedure:** Because `default_branch` is `main`, ensure every `epic/<N>-<slug>` branch forks from `origin/devel` (via `epic-ctl.sh link-branch <N> epic/<N>-<slug> --base devel --checkout` or resetting the empty epic branch to `origin/devel`), squash-merge leaf PRs into `epic/<N>-<slug>`, and open/merge the final epic PR explicitly targeting `devel` using `--merge-method squash`.
- **Signature preservation:** Merge PRs into `devel` via **Squash** or **Merge Commit** (GitHub rebase merge is disabled on `devel` because it strips GPG/SSH commit signatures).
- **Immutable history:** Never force-push `main`, `devel`, or `v*` release tags.
- **Maintainer / Global CODEOWNER:** `@ncouture`.

## Commit & Release Conventions
- Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `feat!:`, `chore:`, `docs:`, `ci:`, `refactor:`, `test:`).
- Dual-track `release-please` manages beta releases on `devel` (`release-please-config-beta.json` with `"release-type": "simple"` -> `.release-please-manifest-beta.json` & `CHANGELOG-BETA.md`) and stable releases on `main` (`release-please-config.json` with `"release-type": "node"` -> `package.json`, `package-lock.json`, `.release-please-manifest.json` & `CHANGELOG.md`).
- Cutting a `vX.Y.Z-beta.N` prerelease on `devel` automatically creates immutable branch `promote/vX.Y.Z-beta.N` and opens a `chore(main): promote vX.Y.Z-beta.N to main` PR targeting `main` (must be merged via **Merge Commit**; after stable release `vX.Y.Z` on `main`, back-merge `main` -> `devel` via **Merge Commit** and sync `.release-please-manifest-beta.json`).
- Never pass `release-type:` as a `release-please-action` workflow input (manifest mode silently ignores `config-file` if `release-type` is passed in `with:`).

## GitHub Actions Security Lab Requirements (Mandatory)
When creating or modifying any workflow under `.github/workflows/`:
1. Declare top-level `permissions: {}` (deny-all) and grant minimal per-job `permissions:` only where needed.
2. Pin 100% of third-party `uses:` references to full 40-character commit SHAs with `# ratchet:<owner>/<action>@<tag>` annotations (only verified SLSA reusable watcher workflows may use `# ratchet:exclude` on a full semver tag).
3. Pass `persist-credentials: false` on every `actions/checkout` step.
4. NEVER use `pull_request_target`, untrusted `workflow_run` execution, or `issue_comment` code execution.
5. NEVER interpolate `${{ github.event.* }}`, `${{ github.head_ref }}`, `${{ inputs.* }}`, or `${{ secrets.* }}` inside any `run:` block. Pass dynamic values via step `env:` and double-quote `"$VAR"` under `set -euo pipefail`.
6. Isolate build jobs from SLSA provenance attestation jobs (`id-token: write`, `attestations: write`, `contents: read` — never grant `contents: write` to the attestation job).
7. Never hardcode personal usernames, organization names, secrets, or tokens in source files, workflows, or scripts.
