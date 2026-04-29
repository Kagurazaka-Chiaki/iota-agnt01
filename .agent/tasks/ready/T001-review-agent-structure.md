# T001 - Review Agent Workspace Structure

Status: READY

## Goal

Check whether the initial agent workspace contains the expected control files and task folders.

## Scope

Allowed files:
- `.agent/RUNLOG.md`
- `.agent/BLOCKERS.md`
- `.agent/STATE.md`

Read-only files:
- `README.md`
- `AGENTS.md`
- `prompt.md`
- `.agent/RULES.md`
- `.agent/METAPLAN.md`
- `.agent/INDEX.md`
- `.agent/tasks/`
- `.agent/batches/`

## Steps

1. Check whether the expected root files exist:
   - `README.md`
   - `AGENTS.md`
   - `prompt.md`
   - `.agent/`
2. Check whether the expected `.agent/` files exist:
   - `RULES.md`
   - `METAPLAN.md`
   - `INDEX.md`
   - `STATE.md`
   - `RUNLOG.md`
   - `BLOCKERS.md`
   - `REVIEW.md`
3. Check whether task and batch folders exist.
4. Record the result in `.agent/RUNLOG.md`.
5. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- `.agent/RUNLOG.md` contains the structure review result.
- `.agent/STATE.md` records `Last successful task: T001` if the review succeeds.
- No files outside Scope are modified.

## Checks

Allowed checks:

```bash
find .agent -maxdepth 3 -type f
git diff --stat
```

## Do Not

- Do not modify `README.md`.
- Do not modify `AGENTS.md`.
- Do not modify `prompt.md`.
- Do not create new tasks.
- Do not execute unlisted tasks.
- Do not run `git commit`.

## Fallback

If the expected structure is missing or inconsistent:

1. Write a blocker entry to `.agent/BLOCKERS.md`.
2. Record the partial result in `.agent/RUNLOG.md`.
3. Mark this task as blocked.

## Review Notes

Human reviewer should compare RUNLOG claims against actual file tree.
