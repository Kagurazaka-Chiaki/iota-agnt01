# Handoff

This file is a recovery snapshot for interrupted or long-running work.

It should summarize the current state without replacing `.agent/STATE.md`, `.agent/RUNLOG.md`, or `.agent/BLOCKERS.md`.

## Current Snapshot

Active batch:
- `.agent/batches/ready/batch-015-enforce-git-policy-hooks.md` (completed)

Current task:
- none

Last successful task:
- `T015`

Known blockers:
- `2026-05-16 - unscoped-git-policy-hook-request` resolved by explicit T015 activation.

Uncommitted changes:
- `.agent/RUNLOG.md`
- `.agent/STATE.md`
- `.agent/BLOCKERS.md`
- `.agent/policies/GIT_POLICY.md`
- `.agent/reports/ai-review-20260516-batch-015.md`
- `.githooks/`
- `.agent/batches/ready/batch-015-enforce-git-policy-hooks.md`
- `.agent/tasks/ready/T015-enforce-git-policy-hooks.md`
- `.agent/batches/ready/batch-014-archive-spec-kit-notes.md`
- `.agent/history/research/`
- `.agent/tasks/ready/T014-archive-spec-kit-notes.md`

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
- T012 split older RUNLOG entries into `.agent/history/runlog/`.
- T013 created local checkpoint commit `827668f chore(agent): checkpoint policy and runlog history`.
- T014 archived root `prompt.md` into `.agent/history/research/spec-kit-analysis-20260515.md` and removed the root file.
- The archived Spec Kit comparison table was reformatted into section-based Markdown for readability.
- No Spec Kit integration has been promoted into active policy or workflow yet.
- T015 was activated by explicit user decision to make Git policy a hard local constraint for other agents.
- T015 added tracked Git hooks under `.githooks/` and configured `core.hooksPath` to `.githooks`.
- `sh` is not on the PowerShell PATH, but hooks were verified with Git for Windows shell at `D:\Git\bin\sh.exe`.
- T015 AI review report is `.agent/reports/ai-review-20260516-batch-015.md` with `pass-with-notes`.
