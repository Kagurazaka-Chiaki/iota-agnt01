# T002 - Generalize Control Plane

Status: DONE

## Goal

Extract project-neutral control-plane ideas from `OLD/.agent/` into the current template, then remove `OLD/`.

## Scope

Allowed files:
- `README.md`
- `AGENTS.md`
- `prompt.md`
- `.agent/RULES.md`
- `.agent/METAPLAN.md`
- `.agent/INDEX.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/CHECKS.md`
- `.agent/DECISIONS.md`
- `.agent/HANDOFF.md`
- `.agent/UNATTENDED.md`
- `.agent/GIT_POLICY.md`
- `.agent/batches/ready/batch-002-generalize-control-plane.md`
- `.agent/tasks/ready/T002-generalize-control-plane.md`
- `OLD/`

Read-only files:
- `OLD/.agent/`
- `.agent/tasks/templates/`
- `.agent/batches/templates/`

## Steps

1. Add project-neutral control files for stop conditions, checks, decisions, handoff, unattended runs, and optional git checkpoint policy.
2. Update entry documents and indexes so required and conditional reading order is clear.
3. Keep default behavior conservative: no commit, no push, no install, no network, no deletion unless explicitly authorized by an active task.
4. Delete `OLD/` after extraction.
5. Run allowed checks and record the result in `.agent/RUNLOG.md`.
6. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- New control files exist and contain no old project-specific product plan.
- `AGENTS.md`, `prompt.md`, `.agent/INDEX.md`, `.agent/METAPLAN.md`, and `README.md` describe the generalized control plane.
- `OLD/` is removed.
- `.agent/RUNLOG.md` records the extraction and deletion.
- `.agent/STATE.md` records `Last successful task: T002` if the task succeeds.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
find .agent -maxdepth 3 -type f
rg "Design[ ]Forge|Tau[r]i|M[V]P|prov[i]der" .agent README.md AGENTS.md prompt.md
```

## Do Not

- Do not migrate old project roadmap, product names, app names, service-layer details, UI plans, or creative-asset policy.
- Do not modify secrets or environment files.
- Do not run `git commit`.
- Do not run `git push`.
- Do not install dependencies.
- Do not delete anything except `OLD/`.

## Fallback

If project-specific content cannot be separated safely:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Leave `OLD/` in place.

## Review Notes

Human reviewer should inspect `git diff` for project-specific leakage and confirm `OLD/` deletion was the only broad deletion.
