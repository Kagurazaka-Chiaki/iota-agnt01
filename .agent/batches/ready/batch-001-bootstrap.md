# Batch 001 - Bootstrap Review

Status: READY

## Mode

- no network
- no dependency install
- no git commit
- no git push
- no `git add .`
- active batch only

## Max Tasks

3

## Tasks

1. `.agent/tasks/ready/T001-review-agent-structure.md`

## Allowed Commands

```bash
git status
git diff --stat
git diff -- README.md AGENTS.md prompt.md .agent/RULES.md .agent/METAPLAN.md
ls
find .agent -maxdepth 3 -type f
```

## Forbidden Commands

```bash
git push
git commit
git add .
npm install
pip install
uv add
scoop install
winget install
rm -rf
```

## Exit Conditions

Stop when all listed tasks are done or blocked.
Do not continue to unlisted tasks.

## Completion Notes

No run yet.
