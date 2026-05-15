# Handoff

This file is a recovery snapshot for interrupted or long-running work.

It should summarize the current state without replacing `.agent/STATE.md`, `.agent/RUNLOG.md`, or `.agent/BLOCKERS.md`.

## Current Snapshot

Active batch:
- `.agent/batches/ready/batch-011-reorganize-agent-policies.md` (completed)

Current task:
- none

Last successful task:
- `T011`

Known blockers:
- none recorded

## Recovery Order

1. `AGENTS.md`
2. `.agent/RULES.md`
3. `.agent/STOP_CONDITIONS.md`
4. `.agent/policies/GIT_POLICY.md`
5. `.agent/SKILLS.md`
6. `.agent/AI_REVIEW.md`
7. `.agent/METAPLAN.md`
8. `.agent/INDEX.md`
9. `.agent/STATE.md`
10. active batch from `.agent/STATE.md`
11. active task files listed by that batch

## Resume Notes

- Default to conservative, batch-driven execution.
- Do not infer permission from this handoff file.
- Use the active task `Scope` as the write boundary.
- `OLD/` has been removed after extracting project-neutral control-plane rules.
- The repository is now documented as a project-neutral meta agent for submodule-based use.
- Project-local skills now start as proposed and require AI review plus human acceptance before activation.
- AI review is now a checkpoint/batch gate; latest report is `.agent/reports/ai-review-20260429-batch-004.md`.
- Root `prompt.md` has been deleted; use `.agent/prompts/run-batch.md` as the run prompt.
- `.gitignore` has been added; `.agent/` remains trackable.
- `README.en.md` has been added and README files include language links.
- Chinese and English README root directory lists are aligned.
- Initial local commit has been created for the meta agent harness.
- Agent policy files now live under `.agent/policies/`.
- Root `CHANGELOG.md` has been added.
