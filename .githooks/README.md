# Git Hooks

This directory contains repository-tracked hooks that enforce `.agent/policies/GIT_POLICY.md` for local agent work.

Activate them in a clone with:

```bash
git config core.hooksPath .githooks
```

Hooks included:

- `pre-commit` blocks common policy violations before a local commit is created.
- `commit-msg` requires a specific Conventional Commits message and rejects vague agent/tool metadata.
- `pre-push` blocks pushes from this working tree by default.

These hooks are guardrails, not proof of correctness. Review still follows `.agent/RUNLOG.md`, `.agent/BLOCKERS.md`, task status files, AI review reports, `git diff --stat`, `git diff`, and human judgment.
