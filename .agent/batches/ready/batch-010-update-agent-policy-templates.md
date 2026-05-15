# Batch 010 - Update Agent Policy Templates

Status: DONE

## Mode

- no network
- no dependency install
- no git push
- no destructive git
- no `git add .`
- checkpoint commits governed by `.agent/GIT_POLICY.md`
- active batch only

## Max Tasks

1

## Tasks

1. `.agent/tasks/ready/T010-update-agent-policy-templates.md`

## Allowed Commands

```bash
git status --short
git diff --stat
git diff -- .agent/GIT_POLICY.md
git diff -- .agent/CXX_STYLE_POLICY.md
git diff -- .agent/INDEX.md
git diff -- .agent/STATE.md
git diff -- .agent/batches/ready/batch-010-update-agent-policy-templates.md
git diff -- .agent/tasks/ready/T010-update-agent-policy-templates.md
git diff -- .agent/RUNLOG.md
git diff --no-index -- CXX_STYLE_POLICY.md .agent/CXX_STYLE_POLICY.md
git diff --no-index -- GIT_POLICY.md .agent/GIT_POLICY.md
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

Stop when the policy templates are integrated into `.agent`, checks are recorded, or continuing would require unsafe scope expansion.

## Completion Notes

Completed on 2026-05-15.

- Merged root Git policy guidance into `.agent/GIT_POLICY.md` while preserving restricted-agent gates.
- Added `.agent/CXX_STYLE_POLICY.md` from the uploaded root template.
- Updated `.agent/INDEX.md` to reference the C++ style policy.
- Updated `.agent/STATE.md` with factual T010 progress.
- Recorded checks in `.agent/RUNLOG.md`.
