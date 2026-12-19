# Contributing to ncouture/PowerPC-7600-120

Thank you for contributing to `ncouture/PowerPC-7600-120`! This repository follows a hardened dual-branch (`devel` -> `main`) workflow with automated `release-please` versioning and strict GitHub Actions Security Lab controls.

## Branch & Release Model

- **`main` (Repository Default & Protected Production Branch):** Always the GitHub default branch. Accepts pull requests **ONLY** from verified beta release tag promotion branches (`promote/vX.Y.Z-beta.N`), same-repository `devel` (emergency fallback), and bot-authored `release-please--branches--main` release PRs — enforced by the `enforce-main-source-branch` required status check.
- **`devel` (Integration & Beta Release Branch):** All feature, fix, epic, and Dependabot pull requests MUST target `devel` (explicitly change the PR base branch from `main` to `devel`). Merging into `devel` drives automated beta prereleases (`vX.Y.Z-beta.N`) via `release-please` (`release-type: "simple"`, updating only `.release-please-manifest-beta.json` and `CHANGELOG-BETA.md`).
- **Preserve Commit Signatures on Merge:** Merge pull requests into `devel` using **Squash and merge** or **Create a merge commit** (GitHub rebase merge is disabled on `devel` because it strips GPG/SSH commit signatures).
- **No Force-Pushing Protected Branches:** Both `main` and `devel` prohibit force pushes and deletion to preserve immutable tag ancestry and SLSA v1.2 Source Track integrity.

### Day-to-Day Development Flow

1. Sync your local branches before starting work:
   ```bash
   git fetch --all --prune --tags
   git switch devel
   git pull --ff-only origin devel
   ```
2. Create a topic branch from `devel`:
   ```bash
   git switch -c feat/<short-description> devel
   ```
3. Make atomic, **signed** commits (GPG or SSH commit signing enforced by rulesets) using **Conventional Commits**:
   - `feat: ...` -> bumps minor version (or minor pre-1.0)
   - `fix: ...` -> bumps patch version
   - `feat!: ...` or `BREAKING CHANGE:` footer -> bumps major version (or minor pre-1.0; use `Release-As: 1.0.0` to graduate)
   - `docs:`, `chore:`, `ci:`, `refactor:`, `test:` -> non-releasing maintenance commits
4. Rebase your feature branch onto the latest `devel` before opening a PR (never rebase `devel` or `main` themselves):
   ```bash
   git fetch origin devel
   git rebase origin/devel
   ```
5. Open a Pull Request explicitly targeting **`devel`** (not the default branch `main`). All PRs require passing status checks (`workflow-security-audit` and project CI checks) and `@ncouture` review. Merge with **Squash** or **Merge Commit**.

### `/github-epic` Base-Branch Procedure (with `default_branch = main`)

Because `main` is the repository default branch while epic integration targets `devel`:

1. After creating the super-issue and `epic/<N>-<slug>` branch, ensure `epic/<N>-<slug>` is forked from `origin/devel` (either via `epic-ctl.sh link-branch <N> epic/<N>-<slug> --base devel --checkout`, or immediately after `create-super` reset the empty epic branch to `origin/devel` and push with `--force-with-lease`).
2. Run `add-sub`, `start-sub`, `open-leaf-pr`, and `complete-sub --merge-method squash` unmodified against `epic/<N>-<slug>`.
3. Open the final epic integration PR explicitly targeting **`devel`** (`gh pr create --base devel --head epic/<N>-<slug> --draft ...`, then `epic-ctl.sh assign-default <PR>` and `epic-ctl.sh link-dev <N> <PR>`, or run `open-final-pr --draft` followed immediately by `gh pr edit <PR> --base devel`).
4. Squash-merge the final PR into `devel` (`--merge-method squash`) so GitHub produces a verified signed commit on `devel`.

### Automated Beta Tag Promotion to `main` (Maintainers)

1. Merging user-facing Conventional Commits (`feat:` / `fix:`) into `devel` triggers `Release Beta (devel)`, which opens a `-beta` release PR targeting `devel`.
2. Merging the beta release PR into `devel` tags and publishes `vX.Y.Z-beta.N`. The isolated `promote-beta-to-main` job verifies the tag and published prerelease, creates immutable branch `promote/vX.Y.Z-beta.N` at the exact tag commit SHA, and opens `chore(main): promote vX.Y.Z-beta.N to main` targeting `main` (same-repo `devel` -> `main` remains supported as an emergency fallback).
3. Review and merge `promote/vX.Y.Z-beta.N` -> `main` using **Create a merge commit** ONLY (NEVER squash or rebase, so Conventional Commits and shared Git ancestry are preserved for `release-production.yml`).
4. Wait for `Release Production (main)` to open and merge the stable production release PR (`vX.Y.Z`, updating `package.json`, `package-lock.json`, `.release-please-manifest.json`, and `CHANGELOG.md`).
5. Immediately back-merge `main` into `devel` using a **Merge Commit** (NEVER squash) and sync `.release-please-manifest-beta.json` to the released stable version (using the `/github-dot-github` skill's `scripts/sync_upstream.sh --post-release-sync` if using that skill).

## Workflow & Security Requirements

If your pull request modifies `.github/workflows/*.yml`:

- Every workflow MUST declare top-level `permissions: {}` and grant only minimal per-job permissions.
- Every third-party `uses:` action MUST be pinned to a full 40-character commit SHA with `# ratchet:<owner>/<action>@<ref>` comments.
- Every `actions/checkout` step MUST set `persist-credentials: false`.
- NEVER use `pull_request_target`, untrusted `workflow_run` execution, or `${{ github.event.* }}` / `${{ github.head_ref }}` / `${{ inputs.* }}` / `${{ secrets.* }}` inside `run:` blocks. Pass dynamic values via step `env:` and double-quote variables under `set -euo pipefail`.

## Code of Conduct

Participation in this project is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).
