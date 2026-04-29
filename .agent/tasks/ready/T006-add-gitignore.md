# T006 - Add Gitignore

Status: DONE

## Goal

Add a project-neutral `.gitignore` for the meta agent repository.

## Scope

Allowed files:
- `.gitignore`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/reports/ai-review-20260429-batch-006.md`
- `.agent/batches/ready/batch-006-add-gitignore.md`
- `.agent/tasks/ready/T006-add-gitignore.md`

Read-only files:
- `README.md`
- `.agent/GIT_POLICY.md`
- `.agent/AI_REVIEW.md`

## Steps

1. Create `.gitignore` with project-neutral ignores.
2. Keep `.agent/` files trackable by default.
3. Create an AI review report for this checkpoint.
4. Record the result in `.agent/RUNLOG.md`.
5. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- `.gitignore` exists.
- `.gitignore` ignores OS/editor/temp/secrets/common build artifacts.
- `.gitignore` does not ignore `.agent/`, `.agent/logs/`, or `.agent/reports/`.
- T006 and batch-006 are marked done.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
rg "\\.agent|\\.env|node_modules|__pycache__|target|dist" .gitignore
Test-Path .gitignore
```

## Do Not

- Do not ignore `.agent/`.
- Do not run `git push`.
- Do not install dependencies.
- Do not delete files.

## Fallback

If a project-neutral ignore list cannot be chosen safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Leave `.gitignore` absent.

## Review Notes

Human reviewer should confirm target projects can still customize their own `.gitignore`.
