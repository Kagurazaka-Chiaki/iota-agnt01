# T015 - Enforce Git Policy Hooks

Status: DONE

## Goal

Make the repository Git policy a local hard constraint for future agent use by adding tracked Git hooks and activating them in this working tree.

## Scope

Allowed files:
- `.githooks/README.md`
- `.githooks/commit-msg`
- `.githooks/pre-commit`
- `.githooks/pre-push`
- `.agent/policies/GIT_POLICY.md`
- `.agent/RUNLOG.md`
- `.agent/BLOCKERS.md`
- `.agent/STATE.md`
- `.agent/HANDOFF.md`
- `.agent/reports/ai-review-20260516-batch-015.md`
- `.agent/batches/ready/batch-015-enforce-git-policy-hooks.md`
- `.agent/tasks/ready/T015-enforce-git-policy-hooks.md`

Allowed local configuration:
- `git config core.hooksPath .githooks`

Read-only files:
- `AGENTS.md`
- `.agent/RULES.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/SKILLS.md`
- `.agent/AI_REVIEW.md`
- `.agent/METAPLAN.md`
- `.agent/INDEX.md`
- `.agent/batches/ready/batch-014-archive-spec-kit-notes.md`
- `.agent/tasks/ready/T014-archive-spec-kit-notes.md`

## Steps

1. Create a scoped batch and task for Git policy hook enforcement.
2. Add tracked hooks under `.githooks/`.
3. Update Git policy to document hook enforcement and installation.
4. Activate the hooks with local `core.hooksPath`.
5. Update `.agent/STATE.md`, `.agent/HANDOFF.md`, `.agent/RUNLOG.md`, and blocker state.
6. Run targeted checks.

## Success Criteria

- `.githooks/pre-commit` blocks commits that violate repository Git policy checks implemented by the hook.
- `.githooks/commit-msg` blocks vague or non-Conventional-Commits messages.
- `.githooks/pre-push` blocks agent pushes by default.
- `.agent/policies/GIT_POLICY.md` documents tracked hook enforcement and local activation.
- Local `core.hooksPath` is set to `.githooks`.
- Audit files record the decision and work performed.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff -- .githooks/README.md .githooks/commit-msg .githooks/pre-commit .githooks/pre-push
git diff -- .agent/policies/GIT_POLICY.md
git diff -- .agent/RUNLOG.md .agent/BLOCKERS.md .agent/STATE.md .agent/HANDOFF.md
git diff -- .agent/reports/ai-review-20260516-batch-015.md
git diff -- .agent/batches/ready/batch-015-enforce-git-policy-hooks.md .agent/tasks/ready/T015-enforce-git-policy-hooks.md
git config core.hooksPath
sh .githooks/pre-commit
sh .githooks/commit-msg <message-file>
```

Allowed configuration command:

```bash
git config core.hooksPath .githooks
```

## Do Not

- Do not run `git push`.
- Do not install dependencies.
- Do not create a checkpoint commit unless checkpoint gate requirements are satisfied.
- Do not weaken existing Git policy restrictions.
- Do not modify files outside Scope.

## Fallback

If this task cannot be completed safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Stop if continuing would violate scope.

## Review Notes

Review should verify that the hooks are conservative, auditable, and do not silently loosen `.agent/policies/GIT_POLICY.md`.

## Reusable Skill Notes

- Proposed skill candidate: none
- Skill registry update needed: no
- AI review focus: hook enforcement coverage, local config risk, and no policy weakening
