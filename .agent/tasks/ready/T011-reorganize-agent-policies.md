# T011 - Reorganize Agent Policies

Status: DONE

## Goal

Move agent policy documents into `.agent/policies/`, remove root uploaded policy templates, and add a minimal root `CHANGELOG.md`.

## Scope

Allowed files:
- `AGENTS.md`
- `README.md`
- `README.en.md`
- `CHANGELOG.md`
- `GIT_POLICY.md`
- `CXX_STYLE_POLICY.md`
- `.agent/policies/GIT_POLICY.md`
- `.agent/policies/CXX_STYLE_POLICY.md`
- `.agent/GIT_POLICY.md`
- `.agent/CXX_STYLE_POLICY.md`
- `.agent/INDEX.md`
- `.agent/METAPLAN.md`
- `.agent/STATE.md`
- `.agent/CHECKS.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/UNATTENDED.md`
- `.agent/HANDOFF.md`
- `.agent/RULES.md`
- `.agent/prompts/bootstrap-project.md`
- `.agent/prompts/run-batch.md`
- `.agent/prompts/review-run.md`
- `.agent/tasks/templates/task.template.md`
- `.agent/batches/templates/batch.template.md`
- `.agent/skills/active/README.md`
- `.agent/RUNLOG.md`
- `.agent/batches/ready/batch-011-reorganize-agent-policies.md`
- `.agent/tasks/ready/T011-reorganize-agent-policies.md`

Explicit deletion permission:
- `GIT_POLICY.md`
- `CXX_STYLE_POLICY.md`
- `.agent/GIT_POLICY.md`
- `.agent/CXX_STYLE_POLICY.md`

Read-only files:
- `.agent/SKILLS.md`
- `.agent/AI_REVIEW.md`
- `.agent/batches/ready/batch-010-update-agent-policy-templates.md`

## Steps

1. Create `.agent/policies/`.
2. Move `.agent/GIT_POLICY.md` and `.agent/CXX_STYLE_POLICY.md` under `.agent/policies/`.
3. Delete root uploaded `GIT_POLICY.md` and `CXX_STYLE_POLICY.md`.
4. Add a minimal root `CHANGELOG.md`.
5. Update active policy references to `.agent/policies/...`.
6. Add `CHANGELOG.md` to the Git policy's usually committed semantic project documents.
7. Update `.agent/STATE.md` and `.agent/RUNLOG.md`.
8. Run targeted verification checks.

## Success Criteria

- `.agent/policies/GIT_POLICY.md` and `.agent/policies/CXX_STYLE_POLICY.md` exist.
- Root `GIT_POLICY.md` and `CXX_STYLE_POLICY.md` are removed.
- Active and template references point to `.agent/policies/GIT_POLICY.md` and `.agent/policies/CXX_STYLE_POLICY.md`.
- Root `CHANGELOG.md` exists with a minimal unreleased skeleton.
- Git policy still preserves forbidden commands, checkpoint gate, allowed checkpoint commands, and no-push policy.
- `.agent/RUNLOG.md` records the task result and checks.

## Checks

Allowed checks:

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
rg "\.agent/GIT_POLICY\.md|\.agent/CXX_STYLE_POLICY\.md|GIT_POLICY.md|CXX_STYLE_POLICY.md|CHANGELOG.md"
rg "git push|git pull|git fetch|git reset --hard|git clean|git rebase|git checkout -- \\.|git restore \\.|git rm|git mv|Checkpoint Commit Gate|Allowed Checkpoint Commands|Push Policy" .agent/policies/GIT_POLICY.md
```

## Do Not

- Do not run `git push`.
- Do not install dependencies.
- Do not modify secrets or environment files.
- Do not rewrite historical runlog or completed task/batch records except where adding the current task record.
- Do not create a checkpoint commit unless `.agent/policies/GIT_POLICY.md` conditions are satisfied and the user explicitly asks for one.

## Fallback

If this task cannot be completed safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Stop if continuing would violate scope.

## Review Notes

Review should focus on path consistency, preservation of Git safety gates, and whether root template deletion is reflected in the diff.

## Reusable Skill Notes

- Proposed skill candidate: none
- Skill registry update needed: no
- AI review focus: policy path migration, deletion scope, and safety gate preservation
