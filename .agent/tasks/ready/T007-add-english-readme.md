# T007 - Add English README

Status: DONE

## Goal

Create an English README and add standard language links at the top of the README files.

## Scope

Allowed files:
- `README.md`
- `README.en.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/reports/ai-review-20260429-batch-007.md`
- `.agent/batches/ready/batch-007-add-english-readme.md`
- `.agent/tasks/ready/T007-add-english-readme.md`

Read-only files:
- `AGENTS.md`
- `.agent/AI_REVIEW.md`
- `.agent/reports/templates/ai-review.template.md`

## Steps

1. Add a language link line near the top of `README.md`.
2. Create `README.en.md` as an English version of `README.md`.
3. Add a matching language link line near the top of `README.en.md`.
4. Create an AI review report for this checkpoint.
5. Record the result in `.agent/RUNLOG.md`.
6. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- `README.en.md` exists.
- Both README files link to each other near the top.
- English README preserves the project-neutral meta-agent meaning.
- T007 and batch-007 are marked done.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
rg "README.en.md|README.md|English|中文" README.md README.en.md
Test-Path README.en.md
```

## Do Not

- Do not introduce a project-specific technology stack.
- Do not remove Chinese README content.
- Do not run `git push`.
- Do not install dependencies.
- Do not delete files.

## Fallback

If the English README cannot be created consistently:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Leave `README.md` unchanged.

## Review Notes

Human reviewer should check translation quality and whether the language links match the desired standard.
