# T010 - Update Agent Policy Templates

Status: DONE

## Goal

Integrate the uploaded Git and C++ policy templates into `.agent` while preserving the constrained agent safety model.

## Scope

Allowed files:
- `.agent/GIT_POLICY.md`
- `.agent/CXX_STYLE_POLICY.md`
- `.agent/INDEX.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/batches/ready/batch-010-update-agent-policy-templates.md`
- `.agent/tasks/ready/T010-update-agent-policy-templates.md`

Read-only files:
- `GIT_POLICY.md`
- `CXX_STYLE_POLICY.md`
- `.agent/RULES.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/SKILLS.md`
- `.agent/AI_REVIEW.md`
- `.agent/METAPLAN.md`
- `.agent/STATE.md`
- `.agent/batches/ready/batch-009-initial-commit.md`

## Steps

1. Read the existing agent control files and uploaded root templates.
2. Merge root `GIT_POLICY.md` guidance into `.agent/GIT_POLICY.md` without weakening existing forbidden commands or checkpoint gates.
3. Add root `CXX_STYLE_POLICY.md` as `.agent/CXX_STYLE_POLICY.md`.
4. Update `.agent/INDEX.md` so future agents can discover the C++ style policy.
5. Run targeted read-only checks and record the result in `.agent/RUNLOG.md`.

## Success Criteria

- `.agent/GIT_POLICY.md` preserves constrained-agent git safety rules and includes the uploaded template's commit guidance.
- `.agent/CXX_STYLE_POLICY.md` exists and contains the uploaded C++ style policy.
- `.agent/INDEX.md` references `.agent/CXX_STYLE_POLICY.md` as relevant for C++ work.
- `.agent/RUNLOG.md` records the task result and checks.
- Root templates remain untouched.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff -- .agent/GIT_POLICY.md
git diff -- .agent/CXX_STYLE_POLICY.md
git diff -- .agent/INDEX.md
git diff -- .agent/STATE.md
git diff -- .agent/batches/ready/batch-010-update-agent-policy-templates.md
git diff -- .agent/tasks/ready/T010-update-agent-policy-templates.md
git diff -- .agent/RUNLOG.md
git diff --no-index -- CXX_STYLE_POLICY.md .agent/CXX_STYLE_POLICY.md
git diff --no-index -- GIT_POLICY.md .agent/GIT_POLICY.md
rg "git push|git pull|git fetch|git reset --hard|git clean|git rebase|git checkout -- \\.|git restore \\.|git rm|git mv|Conventional Commits|C\\+\\+ Style Policy" .agent
```

## Do Not

- Do not delete or modify root `GIT_POLICY.md` or `CXX_STYLE_POLICY.md`.
- Do not weaken existing `.agent/GIT_POLICY.md` forbidden commands or checkpoint gates.
- Do not run `git push`.
- Do not install dependencies.
- Do not create a checkpoint commit unless `.agent/GIT_POLICY.md` conditions are satisfied.

## Fallback

If this task cannot be completed safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Stop if continuing would violate scope.

## Review Notes

Review should focus on whether the merged Git policy preserves the original restricted-agent controls while adding only commit-format and review guidance from the uploaded template.

## Reusable Skill Notes

- Proposed skill candidate: none
- Skill registry update needed: no
- AI review focus: policy weakening, scope, and root template preservation
