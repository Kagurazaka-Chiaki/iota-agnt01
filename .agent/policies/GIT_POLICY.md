# Git Policy

This repository allows policy-governed local checkpoint commits by default.

A checkpoint commit is a recovery and review point. It is not acceptance, approval, or proof of correctness.

This policy also records the repository's general Git workflow and commit-message conventions. General guidance does not loosen the constrained agent rules below.

## Core Principles

1. One commit should express one complete, coherent change.
2. Commits should be easy to review and easy to revert.
3. Do not mix unrelated changes in one commit.
4. Do not commit secrets, credentials, tokens, private keys, or machine-local configuration.
5. Do not commit generated build artifacts unless the repository explicitly requires them.
6. Inspect the diff before every commit.
7. Prefer small, clear commits over large opaque commits.

## Always Forbidden

The agent must not run:

```bash
git push
git pull
git fetch
git reset --hard
git clean
git rebase
git checkout -- .
git restore .
git rm
git mv
```

unless a human explicitly authorizes that operation in a task with clear scope.

The root template also forbids the agent from force-pushing, rewriting history, deleting user-authored files without explanation, hiding failing tests, committing generated binaries, or committing credentials or tokens. Those restrictions are additive to the command list above.

## Checkpoint Commit Gate

Before staging or committing, all of these must be true:

- The active task is complete or at a coherent checkpoint.
- Modified files are inside the active task `Scope`.
- `.agent/RUNLOG.md` records the actual work.
- `.agent/BLOCKERS.md` records any unresolved blocker.
- `.agent/STATE.md` records factual progress.
- Allowed checks were run, or the runlog explains why a check could not run.
- The latest checkpoint or batch has an AI review report, or the runlog records why review was skipped.
- `git status --short` and `git diff --stat` were inspected.
- No secrets, credentials, tokens, private keys, or `.env` files are staged.
- No deletion is staged unless the active task explicitly allowed deletion.
- The commit message is specific and reviewable.

## Allowed Checkpoint Commands

When the gate is satisfied, the agent may run:

```bash
git status --short
git diff --stat
git diff
git add -A
git diff --cached --stat
git diff --cached
git commit -m "<message>"
git log --oneline -1
```

Do not use `git add .`; use `git add -A` only after reviewing the diff and deletion scope.

## Commit Cadence

Create a local checkpoint commit after:

- a completed batch
- a completed milestone
- a verified scaffold or feature
- a planning-only refinement that changes control files
- a safe stop point before a long unattended run ends

AI review should happen before the checkpoint commit when feasible. If the review happens after commit, record that ordering and the reason in `.agent/RUNLOG.md`.

Avoid commits for half-written changes unless stopping without a checkpoint would make recovery harder. If a partial checkpoint is necessary, state the residual risk in the commit message and runlog.

## Commit Message Format

Commit messages must use Conventional Commits style:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

For reusable templates, toolchain changes, builds, and APIs, concise English messages are recommended because they are easier to search and align with ecosystem tooling.

Recommended types:

```text
feat      new feature
fix       bug fix
docs      documentation only
style     formatting only; no code meaning change
refactor  restructuring without feature or bug-fix semantics
perf      performance improvement
test      tests
build     build system, dependencies, CMake, toolchain
ci        CI configuration or pipeline
chore     maintenance
revert    revert an existing commit
```

Recommended scopes:

```text
agent
docs
tasks
batches
app
tooling
```

If a change is breaking, add `!` after the type or scope:

```text
feat(api)!: change parser result format
```

Alternatively, describe it in a footer:

```text
BREAKING CHANGE: parser result now returns structured diagnostics.
```

The message must describe the actual change, not the tool used to make it.

Good:

```text
fix(cmake): correct clang-cl debug preset
```

Bad:

```text
chore: codex changes
```

Avoid vague summaries:

```text
update
fix
misc
wip
done
```

## Commit Granularity

A commit should usually modify one logical area or complete one clear goal.

Good:

```text
fix(lexer): handle escaped newline tokens
test(lexer): add escaped newline coverage
```

Bad:

```text
fix: update lexer, rewrite README, change CMake presets, reformat all files
```

If one work session contains multiple independent changes, split them into separate commits when checkpoint conditions allow committing.

## Branch Strategy

Small, safe personal-repository changes may be made directly on the current branch.

Use a feature branch when:

1. The change is large.
2. The change is experimental.
3. The change affects project structure.
4. The change is heavily AI-generated or AI-assisted.
5. The change may break existing behavior.

Recommended branch names:

```text
feat/<short-name>
fix/<short-name>
refactor/<short-name>
docs/<short-name>
experiment/<short-name>
```

Unless explicitly authorized, do not force-push or rewrite shared history.

## Files To Avoid Committing

Do not commit:

```text
build/
out/
dist/
.cache/
.tmp/
temp/
*.o
*.obj
*.exe
*.dll
*.so
*.dylib
*.class
*.pdb
*.ilk
*.log
.env
.env.*
```

Do not commit machine-local editor state unless it is intentional repository-level configuration.

Usually avoid committing:

```text
.vscode/
.idea/
CMakeUserPresets.json
```

## Files Usually Worth Committing

Usually commit project source, tests, docs, scripts, and shared configuration such as:

```text
README.md
CHANGELOG.md
AGENTS.md
.agent/policies/GIT_POLICY.md
.agent/policies/CXX_STYLE_POLICY.md
TODO.md
ROADMAP.md
CMakeLists.txt
CMakePresets.json
src/
include/
tests/
docs/
scripts/
```

For C++ repositories, usually commit shared tooling files such as:

```text
.clang-format
.clang-tidy
.editorconfig
CMakePresets.json
vcpkg.json
conanfile.txt
conanfile.py
```

## AI-Assisted Commit Policy

AI agents may assist with editing, refactoring, generating, or explaining code.

AI agents may commit only when all checkpoint gate requirements above are satisfied and:

1. The requested task is explicit.
2. The working-tree diff has been inspected.
3. Modified files are limited to the requested task scope.
4. No unrelated files are included.
5. No secrets or machine-local paths are included.
6. Relevant builds or tests were run when applicable, or the runlog records why not.
7. The commit message specifically describes the actual change.

AI-assisted commit messages must follow the same rules as human commit messages:

1. Use Conventional Commits style.
2. Describe the actual change.
3. Do not mention AI, Codex, assistant, model names, or tools.
4. Do not use vague summaries that hide the change.

Commit trailers must not contain AI-assistance metadata. Do not add fields such as:

```text
Co-authored-by
Signed-off-by
Generated-by
Assisted-by
```

`Co-authored-by` is only for real human co-authors.

Forbidden:

```text
Co-authored-by: Codex <codex@example.com>
Assisted-by: AI Assistant
Generated-by: GPT
```

## Pre-Commit Checklist

Before committing, inspect:

```text
git status
git diff
git diff --staged
```

Confirm:

1. Is this a coherent change?
2. Are unrelated files excluded?
3. Are generated files excluded unless explicitly required?
4. Are secrets, credentials, tokens, and machine-local paths excluded?
5. Does the commit message explain the actual change?
6. Were relevant builds or tests run, or was the reason for skipping them recorded?

## Push Policy

The agent must never push. Publishing, pushing, tagging, deploying, or changing remotes is a human decision.

## Hook Enforcement

This repository tracks Git hooks in `.githooks/` to make the policy executable for local agent work.

Local clones that accept this policy must activate the hooks:

```bash
git config core.hooksPath .githooks
```

The hooks are conservative enforcement gates:

- `pre-commit` blocks staged secrets, environment files, common build artifacts, undeclared deletions, and hook/policy changes without audit-log updates.
- `commit-msg` requires Conventional Commits style and blocks vague commit subjects or AI/tool metadata trailers.
- `pre-push` blocks pushes by default because publishing is always a human decision.

These hooks do not replace human review. Passing a hook only means the implemented local checks did not find a policy violation.

## Repository-Specific Rules

Keep repository-specific exceptions short and explicit.

### Build Artifacts

Do not commit:

```text
build/
out/
```

### Generated Files

Generated files are not committed by default unless an active task explicitly requires them.

### Lockfiles

Record dependency lockfile policy here when this repository introduces one.

### Test Commands

Record canonical test commands here when this repository introduces them.

### Build Commands

Record canonical build commands here when this repository introduces them.

### Formatting Commands

Record canonical formatting commands here when this repository introduces them.

### Release And Tag Policy

Publishing, pushing, tagging, and release operations require human decisions and are not agent-default actions.
