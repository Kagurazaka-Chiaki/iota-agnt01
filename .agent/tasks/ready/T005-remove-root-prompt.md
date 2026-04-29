# T005 - Remove Root Prompt

Status: DONE

## Goal

Remove the root `prompt.md` file and point users to the prompt library under `.agent/prompts/`.

## Scope

Allowed files:
- `prompt.md`
- `README.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/reports/ai-review-20260429-batch-005.md`
- `.agent/batches/ready/batch-005-remove-root-prompt.md`
- `.agent/tasks/ready/T005-remove-root-prompt.md`

Read-only files:
- `AGENTS.md`
- `.agent/INDEX.md`
- `.agent/prompts/`
- `.agent/batches/ready/`
- `.agent/tasks/ready/`

## Steps

1. Delete root `prompt.md`.
2. Update `README.md` so root file list and usage flow no longer refer to root `prompt.md`.
3. Keep historical RUNLOG and old task references unchanged.
4. Create an AI review report for this checkpoint.
5. Record the result in `.agent/RUNLOG.md`.
6. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- Root `prompt.md` no longer exists.
- README points users to `.agent/prompts/run-batch.md`.
- Historical audit records are not rewritten.
- T005 and batch-005 are marked done.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
rg "prompt.md" README.md AGENTS.md .agent
Test-Path prompt.md
```

## Do Not

- Do not delete `.agent/prompts/`.
- Do not rewrite historical run logs or old completed tasks just to remove historical mentions.
- Do not run `git push`.
- Do not install dependencies.

## Fallback

If deleting root `prompt.md` leaves current entry documentation inconsistent:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Restore or keep `prompt.md`.

## Review Notes

Human reviewer should confirm only the root prompt file was removed and prompt library remains available.
