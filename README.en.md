# iota-agnt01

[中文](README.md) | [English](README.en.md)

> Agent more. Agency less.
> Less agency. More agent.

A project-neutral **meta agent** template for generating a long-running, reviewable, auditable, and recoverable `.agent/` control plane inside real projects.

## What This Repository Is

This repository is not an application template and is not tied to any specific technology stack. It is meant to be added as a `git submodule` to the real project you want to build, such as a weekend-project utility, desktop app, script tool, or experimental prototype.

It provides a file-system Agent Harness. It does not assume a specific platform, and it does not treat the agent as trusted. Instead, it constrains AI work through auditable protocols:

- Tasks must be split into small files.
- Each run must be bound to a batch.
- Each task must declare Scope, Success Criteria, Do Not, and Fallback.
- When blocked, the agent must write to `.agent/BLOCKERS.md` instead of improvising.
- When work is completed, the agent must write logs and create local checkpoint commits when policy conditions are met.
- The agent may organize repeated experience as a proposed skill, but may not activate it automatically.
- Each batch/checkpoint should produce an AI review report for human review.
- The human reviewer ultimately checks logs, blockers, task state, commits, and `git diff`.

The long-term goal is to let a well-prepared small project run unattended for a long time: start it before sleep, let it run for 8 hours, and wake up to a locally reviewable project result. This template breaks that goal into rules, tasks, batches, checks, logs, archives, and local commit mechanics. It does not claim that any project can safely run unattended for 8 hours today.

## Root Directory Constraint

This repository root should stay limited to project-neutral entry files and release metadata:

```text
README.md
README.en.md
CHANGELOG.md
AGENTS.md
LICENSE
.agent/
```

All agent capabilities, protocols, templates, queues, logs, and review files live under `.agent/`.

## Control Plane

The core files under `.agent/` define runtime boundaries, stop conditions, batches, tasks, logs, blockers, and review flow. Additional files such as `CHECKS`, `DECISIONS`, `HANDOFF`, `UNATTENDED`, and `policies/` provide reusable protocols.

By default, the agent may create local checkpoint commits after satisfying `.agent/policies/GIT_POLICY.md`. It must still not push, install dependencies, access the network, read secrets, run destructive git commands, or delete files unless the active batch and task explicitly allow it.

## `.agent/` Structure

```text
.agent/
  RULES.md              # runtime permissions and boundaries
  STOP_CONDITIONS.md    # conditions that require stopping, blocking, or human judgment
  AI_REVIEW.md          # AI review rules after batches/checkpoints
  SKILLS.md             # project-local skill registry
  CHECKS.md             # generic check principles and failure-record format
  METAPLAN.md           # planning, task, batch, log, and archive rules
  INDEX.md              # control-plane entry index
  STATE.md              # current batch, task, and latest progress
  RUNLOG.md             # run log index and recent summaries
  BLOCKERS.md           # blocker records
  HANDOFF.md            # interruption recovery snapshot
  UNATTENDED.md         # long-running unattended run protocol
  DECISIONS.md          # control-plane decision records
  tasks/                # inbox / ready / doing / done / blocked / archive / templates
  batches/              # ready / done / archive / templates
  skills/               # active / proposed / archive / templates
  logs/                 # long log shards and structured run records
  reports/              # human and AI review reports
  policies/             # reusable policies such as Git and C++ style
  prompts/              # bootstrap, split, run, and review prompts for Codex / agents
  schemas/              # task and batch file shape documentation
```

## Minimal Usage Flow

1. Add this repository as a submodule to a real project, or copy the entry files and `.agent/` control plane.
2. Ask Codex / the agent to generate that project's own `.agent/` from these instructions.
3. Adapt project-specific control files:
   - `AGENTS.md`
   - `.agent/RULES.md`
   - `.agent/METAPLAN.md`
   - `.agent/policies/GIT_POLICY.md`
   - `.agent/UNATTENDED.md`
   - `.agent/SKILLS.md`
   - `.agent/AI_REVIEW.md`
4. Put large goals into `.agent/tasks/inbox/`.
5. Use `.agent/prompts/split-goal-into-tasks.md` to split goals into `ready/` tasks.
6. Use `.agent/batches/templates/batch.template.md` to create a batch.
7. Give `.agent/prompts/run-batch.md` to Codex / the agent and require it to execute only the active batch.
8. Review the run with:

```bash
git status
git diff --stat
git diff
```

Then read:

```text
.agent/RUNLOG.md
.agent/BLOCKERS.md
.agent/tasks/done/
.agent/tasks/blocked/
.agent/reports/
```

If local checkpoint commits are enabled, also review the latest commit:

```bash
git log --oneline -5
git show --stat HEAD
```

Each batch or checkpoint should also produce an AI review report under `.agent/reports/`:

```text
ai-review-YYYYMMDD-<batch-or-run>.md
```

AI review finds risk; it does not accept the work.

## Skills

Project-local skills capture reusable workflows, tool experience, and project knowledge. They live under `.agent/skills/` and are indexed by `.agent/SKILLS.md`.

- `active/`: accepted skills that may be used by default.
- `proposed/`: candidate skills created or imported by AI; not used by default.
- `archive/`: rejected, replaced, or historical skills.
- `templates/`: skill templates.

The agent may create a proposed skill when task scope allows it. A proposed skill must pass AI review and human acceptance before it can move into `active/`.

## Unattended Goal

The recommended starting point for long unattended runs is:

- `conservative`
- `batch-driven`
- create a local commit after each verifiable checkpoint
- stop or block immediately when a stop condition is hit

An 8-hour unattended run additionally requires a readiness gate: the task chain is decision-complete, checks are clear, failure thresholds are explicit, commit cadence is clear, log archival works, and the working tree has no unknown changes that would pollute commits.

## File Size and Archival

This Harness is file-based, so primary files should stay readable. Long-running files such as `RUNLOG.md`, plans, history, and TODO-style files use an 800-1000 line soft limit:

- Primary files keep indexes, summaries, and recent entries.
- Long records are sharded by date, batch, or run id under `.agent/logs/`, `.agent/reports/`, or future history directories.
- Shards should remain reviewable; do not move unreadable long context into another single file.

## Future Direction

The current implementation is a file-system protocol: simple, transparent, easy to copy, and easy to review. Future versions may add a more harness-like bootstrap, runner, or dashboard without changing the audit principles. v1 intentionally avoids scripts and platform dependencies.

## Core Principle

AI may execute, but it cannot certify itself.
Agent output is untrusted by default and must be reviewed through task protocols, logs, blockers, local commits, diffs, and human judgment.
