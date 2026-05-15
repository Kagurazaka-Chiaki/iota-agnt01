# Blockers

This file records tasks that could not be completed safely.

## Entry Template

```markdown
### T000 - task-title

Status: unresolved | resolved

Reason:
- why the task could not be completed safely

Required human decision:
- what the user must decide

Suggested next action:
- rewrite task, narrow scope, provide missing file, or skip
```

## Entries

### 2026-05-16 - unscoped-git-policy-hook-request

Status: resolved

Reason:
- User requested making Git policy a hard constraint for other agents by adding a Git hook, but the active batch is already `DONE` and `.agent/STATE.md` has `Current task: none`.
- `.agent/RULES.md` requires work to stay inside the active batch, and `.agent/STOP_CONDITIONS.md` treats required changes outside active task scope as a stop condition.

Required human decision:
- Create or activate a scoped task/batch that explicitly permits Git policy hook work.

Suggested next action:
- Define a task with scope for `.agent/policies/GIT_POLICY.md`, a tracked hook path such as `.githooks/`, any installer/config script if desired, and the exact checks the hook must enforce.

Resolution:
- User explicitly activated T015 as an agent-capability decision on 2026-05-16.
