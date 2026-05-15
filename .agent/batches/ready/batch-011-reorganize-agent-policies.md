# Batch 011 - Reorganize Agent Policies

Status: DONE

## Mode

- no network
- no dependency install
- no git push
- no destructive git outside explicit deletion scope
- no `git add .`
- checkpoint commits governed by `.agent/policies/GIT_POLICY.md`
- active batch only

## Max Tasks

1

## Tasks

1. `.agent/tasks/ready/T011-reorganize-agent-policies.md`

## Allowed Commands

```bash
git status --short
git diff --stat
git diff -- AGENTS.md README.md README.en.md CHANGELOG.md
git diff -- .agent/policies/GIT_POLICY.md .agent/policies/CXX_STYLE_POLICY.md
git diff -- .agent/GIT_POLICY.md .agent/CXX_STYLE_POLICY.md GIT_POLICY.md CXX_STYLE_POLICY.md
git diff -- .agent/INDEX.md .agent/METAPLAN.md .agent/STATE.md .agent/CHECKS.md .agent/UNATTENDED.md .agent/HANDOFF.md .agent/RULES.md
git diff -- .agent/STOP_CONDITIONS.md .agent/skills/active/README.md
git diff -- .agent/prompts/bootstrap-project.md .agent/prompts/run-batch.md .agent/prompts/review-run.md
git diff -- .agent/tasks/templates/task.template.md .agent/batches/templates/batch.template.md
git diff -- .agent/batches/ready/batch-011-reorganize-agent-policies.md .agent/tasks/ready/T011-reorganize-agent-policies.md .agent/RUNLOG.md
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

Stop when policy files are reorganized, root templates are removed, `CHANGELOG.md` exists, references are updated, and checks are recorded.

## Completion Notes

Completed on 2026-05-15.

- Moved policy files into `.agent/policies/`.
- Removed root uploaded policy templates.
- Added root `CHANGELOG.md`.
- Updated active control-plane references to the new policy paths.
- Recorded checks in `.agent/RUNLOG.md`.
