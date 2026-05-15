# T014 - Archive Spec Kit Notes

Status: DONE

## Goal

Archive the root `prompt.md` Spec Kit analysis as an external research note for later review.

## Scope

Allowed files:
- `prompt.md`
- `.agent/history/research/README.md`
- `.agent/history/research/spec-kit-analysis-20260515.md`
- `.agent/RUNLOG.md`
- `.agent/STATE.md`
- `.agent/batches/ready/batch-014-archive-spec-kit-notes.md`
- `.agent/tasks/ready/T014-archive-spec-kit-notes.md`

Explicit deletion permission:
- `prompt.md`

Read-only files:
- `AGENTS.md`
- `.agent/RULES.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/policies/GIT_POLICY.md`
- `.agent/SKILLS.md`
- `.agent/AI_REVIEW.md`
- `.agent/METAPLAN.md`
- `.agent/INDEX.md`
- `.agent/STATE.md`
- `.agent/batches/ready/batch-013-checkpoint-control-plane-history.md`

## Steps

1. Create `.agent/history/research/`.
2. Copy root `prompt.md` content to `.agent/history/research/spec-kit-analysis-20260515.md`.
3. Add a README describing research-history purpose.
4. Delete root `prompt.md`.
5. Update `.agent/STATE.md` and `.agent/RUNLOG.md`.
6. Run targeted checks.

## Success Criteria

- Root `prompt.md` is removed.
- `.agent/history/research/spec-kit-analysis-20260515.md` exists and contains the archived Spec Kit analysis.
- `.agent/history/research/README.md` explains that research notes are not active policy.
- `.agent/RUNLOG.md` records the archive action.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff -- .agent/history/research/README.md .agent/history/research/spec-kit-analysis-20260515.md prompt.md
git diff -- .agent/RUNLOG.md .agent/STATE.md
git diff -- .agent/batches/ready/batch-014-archive-spec-kit-notes.md .agent/tasks/ready/T014-archive-spec-kit-notes.md
Test-Path prompt.md
Test-Path .agent/history/research/spec-kit-analysis-20260515.md
rg "Spec Kit|iota-agnt01|execution governance" .agent/history/research/spec-kit-analysis-20260515.md
```

## Do Not

- Do not implement Spec Kit integration.
- Do not change active policies, README positioning, or task schemas.
- Do not run `git push`.
- Do not install dependencies.
- Do not create a checkpoint commit unless explicitly requested.

## Fallback

If this task cannot be completed safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Stop if continuing would violate scope.

## Review Notes

Review should confirm the root prompt was preserved in the research archive before deletion.

## Reusable Skill Notes

- Proposed skill candidate: none
- Skill registry update needed: no
- AI review focus: archive completeness and no premature policy changes
