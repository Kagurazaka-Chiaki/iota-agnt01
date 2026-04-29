# T004 - Add Skills and AI Review

Status: DONE

## Goal

Add project-local skill lifecycle rules and an AI review gate to the file-system harness.

## Scope

Allowed files:
- `README.md`
- `AGENTS.md`
- `prompt.md`
- `.agent/RULES.md`
- `.agent/GIT_POLICY.md`
- `.agent/UNATTENDED.md`
- `.agent/CHECKS.md`
- `.agent/METAPLAN.md`
- `.agent/INDEX.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/REVIEW.md`
- `.agent/SKILLS.md`
- `.agent/AI_REVIEW.md`
- `.agent/skills/`
- `.agent/reports/README.md`
- `.agent/reports/ai-review-20260429-batch-004.md`
- `.agent/reports/templates/ai-review.template.md`
- `.agent/prompts/bootstrap-project.md`
- `.agent/prompts/review-run.md`
- `.agent/prompts/run-batch.md`
- `.agent/tasks/templates/task.template.md`
- `.agent/batches/ready/batch-004-skills-and-ai-review.md`
- `.agent/tasks/ready/T004-add-skills-and-ai-review.md`

Read-only files:
- `.agent/STOP_CONDITIONS.md`
- `.agent/schemas/`
- `.agent/prompts/split-goal-into-tasks.md`

## Steps

1. Add `.agent/skills/` directories and project-local skill lifecycle documentation.
2. Add `.agent/SKILLS.md` as the skill registry.
3. Add `.agent/AI_REVIEW.md` and an AI review report template.
4. Update entry documents and control files so skills and AI review are part of the harness.
5. Update prompts and templates to include proposed skill notes and checkpoint AI review.
6. Record the result in `.agent/RUNLOG.md`.
7. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- Proposed skills do not become active automatically.
- Active skills are the only skills used by default.
- AI review is required at batch/checkpoint gates but does not replace human acceptance.
- Checkpoint commits remain local-only and gated by `.agent/GIT_POLICY.md`.
- `.agent/skills/` structure and `.agent/SKILLS.md` registry are consistent.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
find .agent -maxdepth 4 -type f
rg "SKILLS|AI_REVIEW|skills|proposed|active|ai-review|checkpoint" README.md AGENTS.md prompt.md .agent
```

## Do Not

- Do not create active skills in this task.
- Do not implement scripts or an automatic runner.
- Do not introduce a project-specific tech stack.
- Do not run `git push`.
- Do not install dependencies.
- Do not delete files.

## Fallback

If skill lifecycle or AI review rules cannot be made consistent:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Leave existing checkpoint rules in place.

## Review Notes

Human reviewer should confirm proposed skills require review before activation and AI review remains advisory.
