# T012 - Add RUNLOG History Shards

Status: DONE

## Goal

Archive older `.agent/RUNLOG.md` entries into task-range history shards and keep the main runlog compact.

## Scope

Allowed files:
- `.agent/RUNLOG.md`
- `.agent/history/runlog/README.md`
- `.agent/history/runlog/runlog-T001-T009.md`
- `.agent/INDEX.md`
- `.agent/METAPLAN.md`
- `.agent/STATE.md`
- `.agent/logs/README.md`
- `.agent/batches/ready/batch-012-add-runlog-history-shards.md`
- `.agent/tasks/ready/T012-add-runlog-history-shards.md`

Read-only files:
- `AGENTS.md`
- `.agent/RULES.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/policies/GIT_POLICY.md`
- `.agent/SKILLS.md`
- `.agent/AI_REVIEW.md`
- `.agent/batches/ready/batch-011-reorganize-agent-policies.md`

## Steps

1. Create `.agent/history/runlog/` with a README describing task-range shards.
2. Move T001-T009 factual runlog entries into `.agent/history/runlog/runlog-T001-T009.md`.
3. Keep `.agent/RUNLOG.md` as an index plus recent summaries for T010, T011, and T012.
4. Update `.agent/INDEX.md` and `.agent/METAPLAN.md` to distinguish runlog history from detailed long-form logs.
5. Update `.agent/logs/README.md` only to clarify the distinction.
6. Update `.agent/STATE.md` and record checks.

## Success Criteria

- `.agent/history/runlog/README.md` explains the history shard convention.
- `.agent/history/runlog/runlog-T001-T009.md` contains T001-T009 entries.
- `.agent/RUNLOG.md` contains a history index and T010-T012 recent entries.
- `.agent/RUNLOG.md` is materially shorter than the previous 443 lines.
- `.agent/INDEX.md` and `.agent/METAPLAN.md` document `.agent/history/runlog/`.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff -- .agent/RUNLOG.md .agent/history/runlog/README.md .agent/history/runlog/runlog-T001-T009.md
git diff -- .agent/INDEX.md .agent/METAPLAN.md .agent/STATE.md .agent/logs/README.md
git diff -- .agent/batches/ready/batch-012-add-runlog-history-shards.md .agent/tasks/ready/T012-add-runlog-history-shards.md
rg "T00[1-9]|T010|T011|T012" .agent/RUNLOG.md .agent/history/runlog
```

Manual checks:
- Confirm T001-T009 are in `.agent/history/runlog/runlog-T001-T009.md`.
- Confirm T010-T012 remain in `.agent/RUNLOG.md`.
- Count `.agent/RUNLOG.md` lines and compare against the prior 443-line count.

## Do Not

- Do not alter factual T001-T009 content except moving it into the shard.
- Do not delete `.agent/logs/`.
- Do not run `git push`.
- Do not install dependencies.
- Do not create a checkpoint commit unless `.agent/policies/GIT_POLICY.md` conditions are satisfied and the user explicitly asks for one.

## Fallback

If this task cannot be completed safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Stop if continuing would violate scope.

## Review Notes

Review should confirm the archive is complete, main RUNLOG remains useful as an index, and `.agent/logs/` keeps a separate long-form-log role.

## Reusable Skill Notes

- Proposed skill candidate: none
- Skill registry update needed: no
- AI review focus: runlog coverage, history shard naming, and audit continuity
