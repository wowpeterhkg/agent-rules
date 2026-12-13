# agent-rules — agent instructions

Global house rules (git ceiling, safety, secrets, working agreement) are installed on the
machine and apply here. This file holds only what is true of **this** repo.

Detailed stack rules for this project live in `.agent/rules/`. Read the one that matches what
you are about to touch.

## Stack

- Python 3 standard library (`build.py`), POSIX sh (`bin/airules`, `lib/common.sh`), GitHub Actions.
- No runtime dependencies and no PyYAML. Vendored rule sets under `vendor/books/` are read-only.

## Shape

- `src/` is the source of truth: `core/` always-on, `scoped/` conventions, `skills/` house procedures.
- `dist/` is generated from `src/` plus `vendor/books/` by `build.py`. Never hand-edit it.
- `bin/airules` installs artifacts into OpenCode (`~/.config/opencode`) and Codex (`~/.codex`); `lib/` holds its helpers.
- `vendor/` is immutable and sha256-locked; CI verifies it.

## Build, test, run

- `python3 build.py` — build `dist/`, enforce byte budgets, lint frontmatter, scan for secrets.
- `python3 build.py --lint-only` / `--verify-vendor` — validation only.
- `shellcheck -x -s sh bin/airules lib/common.sh scripts/sync-vendor.sh`.
- `HOME=$(mktemp -d) ./bin/airules install --repo "$PWD" --no-schedule --yes` — install smoke test.
- CI in `.github/workflows/build.yml`: build, stale `dist/`, vendor lock, shellcheck, install/uninstall smoke tests.

## Things that will bite you

<!-- Non-obvious traps: a service that must start first, a migration that is not reversible,
     a test suite that needs a container, a directory that looks dead but is not. -->

## Overrides

<!-- Project rules load after user rules and win on conflict. State any override explicitly,
     e.g. "Unlike the house default, this repo squash-merges." -->

---

## Global guardrails (embedded — do not edit here)

# Git ceiling

Your git authority ends at "PR opened". A human merges — every repo, org, and machine, with no
override, except **Dependabot PRs**: you may configure CI auto-merge for `dependabot[bot]` PRs, and
when asked may `gh pr merge` (never `--admin`) a PR by `app/dependabot` or `dependabot[bot]` once
verified `MERGEABLE` with checks and build/tests green; skip and flag any that fail or conflict.

## Never

- `git merge` into `main`, `master`, `develop`, `release/*`, or the remote's default branch.
- `gh pr merge` on any non-Dependabot PR, or `gh pr merge --admin` on any PR.
- `git push` to a protected or default branch, forced or not.
- `git push --force` or `--force-with-lease` to a branch not created in this session.
- `git rebase`, `git reset --hard`, `git commit --amend`, or history rewriting on a pushed branch.
- Deleting/re-pointing a remote branch; changing push/merge git config; installing/editing hooks.

## Your ceiling

branch → stage explicit paths → commit → push the branch → `gh pr create` → **STOP**.

STOP means: report the PR URL and end the turn. Do not poll for merge, stage a merge command, or
continue into post-merge steps.

## The approved-plan trap

A plan or checklist with a "merge" step means prepare up to the merge and hand it to a human. Plan
approval never approves a merge: open the PR and stop; deploy waits for the human.

## Worktrees

- Run `git rev-parse --show-toplevel` before any git write to confirm the target worktree.
- Never check out a default branch inside a worktree to "sync" it.
- Never remove or delete a worktree with uncommitted or unpushed work.
- Never force a branch checked out elsewhere with `--ignore-other-worktrees`.

## Staging

- Never `git add -A` or `git add .`. Stage changed paths by name.
- Never commit a file unread in this session.
- Stop and ask before committing `.env*`, key files, `node_modules/`, `dist/`, or files over 1 MB.
