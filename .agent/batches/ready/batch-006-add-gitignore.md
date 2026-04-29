# Batch 006 - Add Gitignore

Status: DONE

## Mode

- no network
- no dependency install
- no git push
- no destructive git
- active batch only
- local checkpoint commits are governed by `.agent/GIT_POLICY.md`, but no commit is required for this batch

## Max Tasks

1

## Tasks

1. `.agent/tasks/ready/T006-add-gitignore.md`

## Allowed Commands

```bash
git status
git diff --stat
git diff
ls
rg
```

## Forbidden Commands

```bash
git push
git pull
git fetch
git reset --hard
git clean
git rebase
npm install
pip install
uv add
scoop install
winget install
rm -rf
```

## Exit Conditions

Stop when the listed task is done or blocked.
Do not continue to unlisted tasks.

## Completion Notes

Completed on 2026-04-29.

- Added project-neutral `.gitignore`.
- Kept `.agent/`, `.agent/logs/`, and `.agent/reports/` trackable.
- Created `.agent/reports/ai-review-20260429-batch-006.md`.
