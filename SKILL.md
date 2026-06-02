---
name: ship-to-main
description: "Ship completed local changes to main with a token-efficient fast path: classify workspace drift, detect the repo's shipping policy before choosing a route, run the narrowest meaningful checks, stage only related changes, commit, push or merge through the repo's normal guardrails, and escalate to anchor-level reconciliation only when production path or drift risk is ambiguous. Use when the user says \"ship to main\", \"ship this to main\", \"get this onto main\", \"commit and push to main\", or asks for fast guarded shipping."
---

# Ship To Main

Ship completed work to `main` quickly without pretending speed is the same thing as care. The fast path is narrow evidence, explicit route selection, intentional staging, focused checks, and a named shipped revision. Use full anchor-style reconciliation only when repo facts make the fast path unsafe.

## Fast Evidence Pass

Read only the repo instructions needed for shipping:

- `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/*`
- local ship, release, deploy, contributing, hygiene, or runbook docs when present
- `Makefile`, package manifests, CI workflow files, and obvious test commands when no ship docs exist

Then inspect durable state before mutating anything:

- current branch, upstream, remotes, and `git status --short --branch`
- changed paths with `git diff --name-status`, `git diff --cached --name-status`, and untracked files
- unpushed commits with `git log --oneline @{upstream}..HEAD` when an upstream exists
- target branch state with `git fetch origin` and `git log --oneline HEAD..origin/main`

Avoid broad domain docs unless the diff touches domain behavior, architecture, release policy, migrations, dependencies, generated artifacts, or deployment.

## Ship Policy Detection

Choose the shipping route before pushing.

Inspect repo-specific policy sources:

- configured hooks with `git config --get core.hooksPath`, plus any pre-push or protected-branch hook in that path or `.git/hooks`
- merge wrappers, release scripts, ship scripts, and forge aliases documented by the repo
- hygiene, contributing, release, deployment, and incident docs
- `Makefile` targets and package scripts that name check, health, ship, release, merge, or deploy commands
- CI workflow names, required-looking job names, and branch filters for `main`
- branch protection or PR requirements visible through the forge CLI when available

Treat these as decisive PR-first signals:

- a hook blocks direct pushes to `main`
- docs say direct `main` push is emergency-only, protected, or forbidden
- the repo provides a safe merge wrapper that exists to prevent red or missing CI merges
- CI or release docs say ordinary changes land through PRs
- remote drift overlaps the local commits

When a decisive PR-first signal exists, create or use a feature branch, push that branch, open a PR, wait for required checks, and merge through the repo's normal PR path. Do not attempt a direct `HEAD:main` push first.

Keep the direct-push route available only when the repo allows it, `origin/main` is an ancestor of `HEAD`, every commit since `origin/main` is related to the requested ship, and no hook or doc marks direct push as emergency-only.

## Drift Classification

Classify all material local and remote differences before staging:

- **related**: part of the requested ship or required by the same behavior, files, dependency, migration, or verification target
- **conflicting**: overlaps the requested ship but cannot be combined safely without human judgment
- **unrelated**: work from another task or session; leave it untouched and unstaged
- **unknown**: cannot be classified from available evidence; inspect further, then stop if still unknown

Stage only related files or hunks. Never use `git add .`. Do not stash, reset, delete, overwrite, reformat, or otherwise disturb unrelated work unless the user explicitly asks.

## Verification Selection

Use the narrowest defensible verification first.

Priority order:

1. Commands documented in local ship, hygiene, release, or contributor docs.
2. Repo-level fast checks exposed by `Makefile`, package scripts, CI config, or test config.
3. Targeted tests or checks found by searching the touched files, changed symbols, route names, contract terms, and nearby test names.
4. Broader project-level checks only when risk or blast radius justifies them.

Default policy:

- docs-only: inspect diff and run no tests unless local docs require them
- frontend-only: lint, typecheck, build, or targeted component tests when available
- backend logic: targeted tests first; full suite only for shared behavior or unclear blast radius
- copy, release-note, training, or role-language changes: search for copy, plain-language, update, release-card, and role-based contract tests
- API, schema, metadata, export, or frontend/backend boundary changes: search for backend contract tests, frontend contract tests, generated type checks, and consumer tests
- migrations, dependencies, auth, data loss paths, build config, deploy config, or public API changes: run broader checks or stop with the risk if they are unavailable

If CI later finds a relevant test that local selection missed, add that test to the branch validation before reporting the fix. If a check is slow or unavailable, report the exact gap. Do not spend tokens searching indefinitely for perfect validation.

## Ship Routes

Before committing:

- inspect the staged diff
- confirm unrelated dirty files are not staged
- confirm checks cover the changed behavior well enough
- confirm the commit will land on the repo's documented production path, or on `main` when no separate path exists

Commit with a concise message that describes the shipped behavior.

### Direct Push Route

Use direct push only when policy detection found no PR-first signal and the target state is clean:

- fetch `origin`
- confirm `origin/main` is an ancestor of `HEAD`
- confirm all commits since `origin/main` are related
- push `HEAD:main`

Never force push unless the user explicitly requested it and repo policy allows it.

### PR-First Route

Use PR-first when policy detection requires or favors it:

- create or use a focused feature branch from current `origin/main`
- push the branch and open a PR that references the relevant issue or request
- watch CI through the forge CLI when available
- if CI fails, inspect failed job logs, patch the specific failure, push the fix to the same PR, and wait for the replacement run
- if the same failure pattern repeats after two pushed fixes, stop and report the evidence instead of looping
- before merge, update against current `origin/main` when required by the repo, rerun relevant validation, and wait for green checks on the updated branch
- prefer a repo-provided safe merge wrapper over raw forge merge commands when one exists
- merge only after required checks are green unless the user explicitly invokes an emergency path
- after merge, sync local `main`, confirm `HEAD` matches `origin/main`, prune stale remote branch refs, and confirm the working tree status

Keep incremental fixes on the same PR unless the user asks for a different integration path or the branch becomes unrecoverably blocked.

## Anchor Escalation

Ordinary PR-gated shipping is still the fast path. CI status, a PR, or a merge wrapper alone is not a reason to escalate.

Use full anchor-style reconciliation instead of the fast path only when any of these are true:

- production deployment, release promotion, or live verification is explicitly part of the request
- production path or target branch is ambiguous after policy detection
- multiple worktrees, branches, PRs, or sessions touch related files and the overlap cannot be classified safely
- remote `main` has overlapping drift
- required credentials are missing for the chosen route
- CI, deploy state, or artifact identity makes the exact shipped revision uncertain
- dirty work cannot be confidently classified
- the exact shipped revision cannot be named after the operation

When escalating, follow the `anchor` skill if available. The escalation is evidence-driven, not ceremonial.

## Final Report

End with the facts a future agent would need:

- route used: direct push or PR-first, including why that route was chosen
- target branch and exact commit SHA shipped
- push, PR, merge, deployment, release, build, or safe-merge identifier when applicable
- local checks and CI checks run, including failures fixed along the way
- unrelated work preserved and what was staged
- drift classified as related, conflicting, unrelated, or unresolved unknown
- branch cleanup, remote ref pruning, and whether local `main` matches `origin/main`
- timing notes when useful, separating implementation time, local verification time, CI wait time, and fix cycles
- residual risk or missing verification
