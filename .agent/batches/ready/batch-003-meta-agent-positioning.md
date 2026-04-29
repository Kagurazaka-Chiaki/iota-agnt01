# Batch 003 - Meta Agent Positioning

Status: DONE

## Mode

- no network
- no dependency install
- no git push
- no destructive git
- active batch only
- local checkpoint commit policy may be documented but no commit is required for this batch

## Max Tasks

1

## Tasks

1. `.agent/tasks/ready/T003-meta-agent-positioning.md`

## Allowed Commands

```bash
git status
git diff --stat
git diff
ls
find .agent -maxdepth 3 -type f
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

- Repositioned README around project-neutral meta-agent usage.
- Updated local checkpoint commit policy.
- Updated unattended-run and archive rules.
- Updated prompt and template files to match the new policy.
