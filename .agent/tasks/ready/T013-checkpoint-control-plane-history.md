# T013 - Checkpoint Control Plane History

Status: DONE

## Goal

Create a local checkpoint commit for the completed T010-T012 control-plane updates.

## Scope

Allowed files:
- `AGENTS.md`
- `README.md`
- `README.en.md`
- `CHANGELOG.md`
- `.agent/CHECKS.md`
- `.agent/GIT_POLICY.md`
- `.agent/HANDOFF.md`
- `.agent/INDEX.md`
- `.agent/METAPLAN.md`
- `.agent/RULES.md`
- `.agent/RUNLOG.md`
- `.agent/STATE.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/UNATTENDED.md`
- `.agent/batches/templates/batch.template.md`
- `.agent/batches/ready/batch-010-update-agent-policy-templates.md`
- `.agent/batches/ready/batch-011-reorganize-agent-policies.md`
- `.agent/batches/ready/batch-012-add-runlog-history-shards.md`
- `.agent/batches/ready/batch-013-checkpoint-control-plane-history.md`
- `.agent/history/runlog/README.md`
- `.agent/history/runlog/runlog-T001-T009.md`
- `.agent/logs/README.md`
- `.agent/policies/GIT_POLICY.md`
- `.agent/policies/CXX_STYLE_POLICY.md`
- `.agent/prompts/bootstrap-project.md`
- `.agent/prompts/run-batch.md`
- `.agent/skills/active/README.md`
- `.agent/tasks/templates/task.template.md`
- `.agent/tasks/ready/T010-update-agent-policy-templates.md`
- `.agent/tasks/ready/T011-reorganize-agent-policies.md`
- `.agent/tasks/ready/T012-add-runlog-history-shards.md`
- `.agent/tasks/ready/T013-checkpoint-control-plane-history.md`
- `.agent/reports/ai-review-20260515-batch-013.md`

Explicit deletion permission:
- `.agent/GIT_POLICY.md`

Read-only files:
- `.agent/policies/GIT_POLICY.md`
- `.agent/BLOCKERS.md`

## Steps

1. Inspect `git status --short` and `git diff --stat`.
2. Verify T010-T012 work is recorded in `.agent/RUNLOG.md`.
3. Create an AI review report for this checkpoint.
4. Stage with `git add -A`.
5. Inspect staged stat and staged diff.
6. Commit with a specific Conventional Commit message.
7. Verify the commit with `git log --oneline -1`.

## Success Criteria

- AI review report exists for the checkpoint.
- Staged files are within this task scope.
- `.agent/GIT_POLICY.md` deletion is intentional and replaced by `.agent/policies/GIT_POLICY.md`.
- Local checkpoint commit is created.
- No push is run.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
git add -A
git diff --cached --stat
git diff --cached
git commit -m "chore(agent): checkpoint policy and runlog history"
git log --oneline -1
```

## Do Not

- Do not run `git push`.
- Do not run `git add .`.
- Do not install dependencies.
- Do not modify secrets or environment files.
- Do not stage files outside this task scope.

## Fallback

If this task cannot be completed safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Stop before staging or committing.

## Review Notes

Review should focus on staged scope, intentional policy-file relocation, RUNLOG history continuity, and checkpoint safety.

## Reusable Skill Notes

- Proposed skill candidate: none
- Skill registry update needed: no
- AI review focus: staged scope, deletion authorization, and commit gate
