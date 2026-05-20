---
name: ship-to-main
description: "Ship completed local changes to main with a token-efficient fast path: classify workspace drift, run the narrowest meaningful checks, stage only related changes, commit, push or merge according to repo policy, and escalate to anchor-level reconciliation only when production path or drift risk is ambiguous. Use when the user says \"ship to main\", \"ship this to main\", \"get this onto main\", \"commit and push to main\", or asks for fast guarded shipping."
---

# Ship To Main

Ship completed work to `main` quickly without pretending speed is the same thing as care. The default path is narrow evidence, intentional staging, focused checks, and a named shipped revision. Use full anchor-style reconciliation only when the repo facts make the fast path unsafe.

## Fast Evidence Pass

Read only the repo instructions needed for shipping:

- `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/*`
- local ship, release, deploy, contributing, or runbook docs when present
- `Makefile`, package manifests, CI workflow files, and obvious test commands when no ship docs exist

Then inspect durable state before mutating anything:

- current branch, upstream, remotes, and `git status --short --branch`
- changed paths with `git diff --name-status`, `git diff --cached --name-status`, and untracked files
- unpushed commits with `git log --oneline @{upstream}..HEAD` when an upstream exists
- target branch state with `git fetch origin` and `git log --oneline HEAD..origin/main`

Avoid broad domain docs unless the diff touches domain behavior, architecture, release policy, migrations, dependencies, generated artifacts, or deployment.

## Drift Classification

Classify all material local and remote differences before staging:

- **related**: part of the requested ship or required by the same behavior, files, dependency, migration, or verification target
- **conflicting**: overlaps the requested ship but cannot be combined safely without human judgment
- **unrelated**: work from another task or session; leave it untouched and unstaged
- **unknown**: cannot be classified from available evidence; inspect further, then stop if still unknown

Stage only related files or hunks. Never use `git add .`. Do not stash, reset, delete, overwrite, or reformat unrelated work unless the user explicitly asks.

## Verification Selection

Use the narrowest defensible verification first.

Priority order:

1. Commands documented in local ship or release docs.
2. Targeted tests or checks for the touched files.
3. Project-level commands exposed by `Makefile`, package scripts, CI, or test config.

Default policy:

- docs-only: inspect diff and run no tests unless local docs require them
- frontend-only: lint, typecheck, build, or targeted component tests when available
- backend logic: targeted tests first; full suite only for shared behavior or unclear blast radius
- migrations, dependencies, auth, data loss paths, build config, deploy config, or public API changes: run broader checks or stop with the risk if they are unavailable

If a check is slow or unavailable, report the exact gap. Do not spend tokens searching indefinitely for perfect validation.

## Ship Rules

Before committing:

- inspect the staged diff
- confirm unrelated dirty files are not staged
- confirm checks cover the changed behavior well enough
- confirm the commit will land on the repo's documented production path, or on `main` when no separate path exists

Commit with a concise message that describes the shipped behavior. Push only when the target state is clean:

- fetch `origin`
- push `HEAD:main` only if `origin/main` is an ancestor of `HEAD` and all commits since `origin/main` are related
- if `main` is protected, remote drift overlaps the change, or the repo documents PR-first shipping, use that path instead
- never force push unless the user explicitly requested it and the repo policy allows it

## Anchor Escalation

Use full anchor-style reconciliation instead of the fast path when any of these are true:

- production deployment, release promotion, or live verification is part of the request
- production path or target branch is ambiguous
- multiple worktrees, branches, PRs, or sessions touch related files
- remote `main` has overlapping drift
- CI status, open PR state, deploy state, or artifact identity affects safety
- dirty work cannot be confidently classified
- the exact shipped revision cannot be named after the operation

When escalating, follow the `anchor` skill if available. The escalation is evidence-driven, not ceremonial.

## Final Report

End with the facts a future agent would need:

- target branch and commit SHA shipped
- push, PR, merge, deployment, or release identifier when applicable
- checks run and their result
- unrelated work preserved
- drift classified as related, conflicting, unrelated, or unresolved unknown
- residual risk or missing verification
