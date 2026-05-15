# Batch 015 - Enforce Git Policy Hooks

Status: DONE

## Mode

- no network
- no dependency install
- no git push
- no destructive git outside explicit scope
- no `git add .`
- checkpoint commits governed by `.agent/policies/GIT_POLICY.md`
- active batch only

## Max Tasks

1

## Tasks

1. `.agent/tasks/ready/T015-enforce-git-policy-hooks.md`

## Allowed Commands

```bash
git status --short
git diff --stat
git diff -- .githooks/README.md .githooks/commit-msg .githooks/pre-commit .githooks/pre-push
git diff -- .agent/policies/GIT_POLICY.md
git diff -- .agent/RUNLOG.md .agent/BLOCKERS.md .agent/STATE.md .agent/HANDOFF.md
git diff -- .agent/reports/ai-review-20260516-batch-015.md
git diff -- .agent/batches/ready/batch-015-enforce-git-policy-hooks.md .agent/tasks/ready/T015-enforce-git-policy-hooks.md
git config core.hooksPath
git config core.hooksPath .githooks
sh .githooks/pre-commit
rg
ls
```

## Forbidden Commands

```bash
git push
git pull
git fetch
git reset --hard
git clean
git rebase
git add .
npm install
pip install
uv add
scoop install
winget install
rm -rf
```

## Exit Conditions

Stop when the Git policy hooks are created, local hook path is activated, checks are recorded, or continuing would require unsafe scope expansion.

## Completion Notes

Completed on 2026-05-16.

- Added tracked Git hooks under `.githooks/`.
- Documented hook enforcement in `.agent/policies/GIT_POLICY.md`.
- Activated local hooks with `git config core.hooksPath .githooks`.
- Verified hook scripts with Git for Windows `D:\Git\bin\sh.exe`.
- Created AI review report `.agent/reports/ai-review-20260516-batch-015.md`.
