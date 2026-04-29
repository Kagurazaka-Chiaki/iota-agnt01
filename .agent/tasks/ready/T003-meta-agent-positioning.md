# T003 - Meta Agent Positioning

Status: DONE

## Goal

Reposition this repository as a project-neutral meta agent template that can be added to real projects as a git submodule and used to generate project-specific `.agent/` control planes.

## Scope

Allowed files:
- `README.md`
- `AGENTS.md`
- `prompt.md`
- `.agent/RULES.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/GIT_POLICY.md`
- `.agent/UNATTENDED.md`
- `.agent/CHECKS.md`
- `.agent/METAPLAN.md`
- `.agent/INDEX.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/logs/README.md`
- `.agent/prompts/bootstrap-project.md`
- `.agent/prompts/run-batch.md`
- `.agent/prompts/review-run.md`
- `.agent/batches/templates/batch.template.md`
- `.agent/tasks/templates/task.template.md`
- `.agent/batches/ready/batch-003-meta-agent-positioning.md`
- `.agent/tasks/ready/T003-meta-agent-positioning.md`

Read-only files:
- `.agent/reports/README.md`
- `.agent/schemas/`

## Steps

1. Update README to describe the meta-agent purpose, submodule workflow, `.agent/` directory structure, 8-hour unattended goal, archive rules, and future harness placeholder.
2. Update agent and start-prompt rules so local checkpoint commits are allowed by default only under `GIT_POLICY.md`, while push and dangerous commands remain forbidden.
3. Update git, unattended, checks, logs, metaplan, index, and templates to reflect checkpoint commits and file-size/archive rules.
4. Record the result in `.agent/RUNLOG.md`.
5. Update `.agent/STATE.md` with factual progress.

## Success Criteria

- README clearly explains how this repo is used as a project-neutral meta agent via git submodule.
- Default policy allows local checkpoint commits under audit conditions and still forbids push and dangerous commands.
- Unattended-run docs describe the 8-hour target as a goal with readiness gates.
- Archive rules keep long-running files under an 800-1000 line soft limit through index-plus-shard files.
- `.agent/` directory structure is summarized accurately.

## Checks

Allowed checks:

```bash
git status --short
git diff --stat
git diff
find .agent -maxdepth 3 -type f
rg "git push|git commit|800|1000|submodule|unattended|8" README.md AGENTS.md prompt.md .agent
```

## Do Not

- Do not add a bootstrap script in this task.
- Do not introduce a project-specific tech stack.
- Do not run `git commit`.
- Do not run `git push`.
- Do not install dependencies.
- Do not delete files.

## Fallback

If the policy changes cannot be made consistently:

1. Write an entry to `.agent/BLOCKERS.md`.
2. Mark this task as blocked.
3. Leave existing conservative rules in place.

## Review Notes

Human reviewer should confirm local commit permission is bounded and that `git push` remains forbidden.
