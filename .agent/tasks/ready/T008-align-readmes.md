# T008 - Align READMEs

Status: DONE

## Goal

Align Chinese and English README content after adding `README.en.md`.

## Scope

Allowed files:
- `README.md`
- `README.en.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/reports/ai-review-20260429-batch-008.md`
- `.agent/batches/ready/batch-008-align-readmes.md`
- `.agent/tasks/ready/T008-align-readmes.md`

Read-only files:
- `.agent/AI_REVIEW.md`
- `.agent/reports/templates/ai-review.template.md`

## Steps

1. Compare Chinese and English README structure and key lists.
2. Fix obvious drift while keeping each language natural.
3. Create an AI review report for this checkpoint.
4. Record the result in `.agent/RUNLOG.md`.
5. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- Both README files link to each other.
- Root directory list is aligned between both README files.
- README meaning remains project-neutral.
- T008 and batch-008 are marked done.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
rg "README.en.md|README.md|English|中文|Root Directory|根目录" README.md README.en.md
```

## Do Not

- Do not rewrite both READMEs unnecessarily.
- Do not introduce project-specific stack details.
- Do not run `git push`.
- Do not install dependencies.

## Fallback

If alignment requires broad rewriting:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Leave README files unchanged.

## Review Notes

Human reviewer should confirm the bilingual wording is acceptable.
