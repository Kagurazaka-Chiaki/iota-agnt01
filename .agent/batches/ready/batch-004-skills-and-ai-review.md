# Batch 004 - Skills and AI Review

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

1. `.agent/tasks/ready/T004-add-skills-and-ai-review.md`

## Allowed Commands

```bash
git status
git diff --stat
git diff
ls
find .agent -maxdepth 4 -type f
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

- Added project-local skill registry and `.agent/skills/` lifecycle.
- Added AI review gate and report template.
- Updated entry documents, prompts, checks, git policy, unattended policy, and review docs.
- Created `.agent/reports/ai-review-20260429-batch-004.md`.
