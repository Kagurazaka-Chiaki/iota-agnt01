# Run Log

This file records factual execution history.

Keep this file as an index plus recent summaries. Archive older factual entries into `.agent/history/runlog/` using task-range shard names.

## Entry Template

```markdown
### YYYY-MM-DD HH:MM - T000 task-title

Status: DONE | BLOCKED | SKIPPED

Modified files:
- path/to/file

Checks run:
- command or manual check

Result:
- concise factual result

Notes:
- risks, limitations, or follow-up items
```

## History Index

| Range | File | Notes |
| --- | --- | --- |
| T001-T009 | `.agent/history/runlog/runlog-T001-T009.md` | Archived on 2026-05-15 when RUNLOG was compacted. |

Latest checkpoint commit:
- See `git log --oneline -1` after T013 local checkpoint commit creation.

## Recent Entries

### 2026-05-15 - T010 update-agent-policy-templates

Status: DONE

Modified files:
- `.agent/GIT_POLICY.md`
- `.agent/CXX_STYLE_POLICY.md`
- `.agent/INDEX.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`
- `.agent/batches/ready/batch-010-update-agent-policy-templates.md`
- `.agent/tasks/ready/T010-update-agent-policy-templates.md`

Checks run:
- `git status --short`
- `git diff --stat`
- `git diff -- .agent/GIT_POLICY.md`
- `git diff -- .agent/CXX_STYLE_POLICY.md`
- `git diff -- .agent/INDEX.md`
- `git diff -- .agent/STATE.md`
- `git diff -- .agent/batches/ready/batch-010-update-agent-policy-templates.md`
- `git diff -- .agent/tasks/ready/T010-update-agent-policy-templates.md`
- `git diff -- .agent/RUNLOG.md`
- `git diff --no-index -- CXX_STYLE_POLICY.md .agent/CXX_STYLE_POLICY.md`
- `git diff --no-index -- GIT_POLICY.md .agent/GIT_POLICY.md` with focused output inspection
- `rg "git push|git pull|git fetch|git reset --hard|git clean|git rebase|git checkout -- \\.|git restore \\.|git rm|git mv|Conventional Commits|C\\+\\+ Style Policy" .agent`

Result:
- Merged uploaded root `GIT_POLICY.md` guidance into `.agent/GIT_POLICY.md`.
- Preserved the existing constrained-agent forbidden command list, checkpoint gate, local checkpoint command rules, and no-push policy.
- Added `.agent/CXX_STYLE_POLICY.md` from the uploaded root C++ style template.
- Updated `.agent/INDEX.md` so future agents can discover the C++ style policy for C++ work.
- Updated `.agent/STATE.md` with factual T010 progress.
- Created scoped T010 task and batch records.
- Confirmed `.agent/CXX_STYLE_POLICY.md` matches root `CXX_STYLE_POLICY.md`.

Notes:
- Root `GIT_POLICY.md` and `CXX_STYLE_POLICY.md` were left untouched.
- Plain `git diff -- <path>` produced no output for new untracked files; `git status --short` shows them and `git diff --no-index` was used for content comparison.
- No checkpoint commit was created because this task only requested implementation and verification, not staging or committing.

### 2026-05-15 - T011 reorganize-agent-policies

Status: DONE

Modified files:
- `AGENTS.md`
- `README.md`
- `README.en.md`
- `CHANGELOG.md`
- `.agent/policies/GIT_POLICY.md`
- `.agent/policies/CXX_STYLE_POLICY.md`
- `.agent/INDEX.md`
- `.agent/METAPLAN.md`
- `.agent/STATE.md`
- `.agent/CHECKS.md`
- `.agent/STOP_CONDITIONS.md`
- `.agent/UNATTENDED.md`
- `.agent/HANDOFF.md`
- `.agent/RULES.md`
- `.agent/prompts/bootstrap-project.md`
- `.agent/prompts/run-batch.md`
- `.agent/tasks/templates/task.template.md`
- `.agent/batches/templates/batch.template.md`
- `.agent/skills/active/README.md`
- `.agent/batches/ready/batch-011-reorganize-agent-policies.md`
- `.agent/tasks/ready/T011-reorganize-agent-policies.md`
- `.agent/RUNLOG.md`

Deleted files:
- `GIT_POLICY.md`
- `CXX_STYLE_POLICY.md`
- `.agent/GIT_POLICY.md`
- `.agent/CXX_STYLE_POLICY.md`

Checks run:
- `git status --short`
- `git diff --stat`
- `git diff -- AGENTS.md README.md README.en.md CHANGELOG.md`
- `git diff -- .agent/policies/GIT_POLICY.md .agent/policies/CXX_STYLE_POLICY.md`
- `git diff -- .agent/GIT_POLICY.md .agent/CXX_STYLE_POLICY.md GIT_POLICY.md CXX_STYLE_POLICY.md`
- `git diff -- .agent/INDEX.md .agent/METAPLAN.md .agent/STATE.md .agent/CHECKS.md .agent/UNATTENDED.md .agent/HANDOFF.md .agent/RULES.md`
- `git diff -- .agent/STOP_CONDITIONS.md .agent/skills/active/README.md`
- `git diff -- .agent/prompts/bootstrap-project.md .agent/prompts/run-batch.md .agent/prompts/review-run.md`
- `git diff -- .agent/tasks/templates/task.template.md .agent/batches/templates/batch.template.md`
- `git diff -- .agent/batches/ready/batch-011-reorganize-agent-policies.md .agent/tasks/ready/T011-reorganize-agent-policies.md .agent/RUNLOG.md`
- `rg -uuu --glob '!.git/**' "\.agent/GIT_POLICY\.md|\.agent/CXX_STYLE_POLICY\.md|GIT_POLICY.md|CXX_STYLE_POLICY.md|CHANGELOG.md" .`
- `rg "git push|git pull|git fetch|git reset --hard|git clean|git rebase|git checkout -- \\.|git restore \\.|git rm|git mv|Checkpoint Commit Gate|Allowed Checkpoint Commands|Push Policy" .agent/policies/GIT_POLICY.md`

Result:
- Moved agent policy files into `.agent/policies/`.
- Removed root uploaded `GIT_POLICY.md` and `CXX_STYLE_POLICY.md`.
- Added root `CHANGELOG.md` with an unreleased skeleton.
- Updated active control-plane references and templates to `.agent/policies/GIT_POLICY.md`.
- Updated `.agent/INDEX.md` to reference `.agent/policies/CXX_STYLE_POLICY.md`.
- Added `CHANGELOG.md` and `.agent/policies/` policy files to the Git policy's usually committed document list.
- Updated `.agent/STATE.md` and `.agent/HANDOFF.md` to reflect T011.

Notes:
- Historical T010 and earlier runlog/task/batch references to old policy paths were left intact as historical records.
- No checkpoint commit was created because the user requested implementation only and did not explicitly ask for a commit.

### 2026-05-15 - T012 add-runlog-history-shards

Status: DONE

Modified files:
- `.agent/RUNLOG.md`
- `.agent/history/runlog/README.md`
- `.agent/history/runlog/runlog-T001-T009.md`
- `.agent/INDEX.md`
- `.agent/METAPLAN.md`
- `.agent/STATE.md`
- `.agent/logs/README.md`
- `.agent/batches/ready/batch-012-add-runlog-history-shards.md`
- `.agent/tasks/ready/T012-add-runlog-history-shards.md`

Checks run:
- `git status --short`
- `git diff --stat`
- `git diff -- .agent/RUNLOG.md .agent/history/runlog/README.md .agent/history/runlog/runlog-T001-T009.md`
- `git diff -- .agent/INDEX.md .agent/METAPLAN.md .agent/STATE.md .agent/logs/README.md`
- `git diff -- .agent/batches/ready/batch-012-add-runlog-history-shards.md .agent/tasks/ready/T012-add-runlog-history-shards.md`
- `rg "T00[1-9]|T010|T011|T012" .agent/RUNLOG.md .agent/history/runlog`
- line count for `.agent/RUNLOG.md` returned `172`

Result:
- Created `.agent/history/runlog/`.
- Moved T001-T009 entries into `.agent/history/runlog/runlog-T001-T009.md`.
- Kept `.agent/RUNLOG.md` as a history index plus recent T010-T012 summaries.
- Updated `.agent/INDEX.md` and `.agent/METAPLAN.md` to distinguish runlog history from detailed long-form logs.
- Updated `.agent/logs/README.md` to clarify that detailed logs are separate from archived RUNLOG summaries.
- Updated `.agent/STATE.md` with factual T012 progress.

Notes:
- T001-T009 factual content was preserved in the history shard.
- `.agent/RUNLOG.md` is now 172 lines, down from the prior 443 lines.
- No checkpoint commit was created because the user requested implementation only and did not explicitly ask for a commit.

### 2026-05-15 - T013 checkpoint-control-plane-history

Status: DONE

Modified files:
- `.agent/batches/ready/batch-013-checkpoint-control-plane-history.md`
- `.agent/tasks/ready/T013-checkpoint-control-plane-history.md`
- `.agent/reports/ai-review-20260515-batch-013.md`
- `.agent/STATE.md`
- `.agent/RUNLOG.md`

Checks run:
- `git status --short`
- `git diff --stat`
- `git diff`
- `git add -A`
- `git diff --cached --stat`
- `git diff --cached`
- `git commit -m "chore(agent): checkpoint policy and runlog history"`
- `git log --oneline -1`

Result:
- Created AI review report `.agent/reports/ai-review-20260515-batch-013.md`.
- Staged the completed T010-T013 control-plane changes with `git add -A`.
- Created local checkpoint commit.

Notes:
- No `git push` was run.
- Commit hash is recorded by `git log --oneline -1` after commit creation.

### 2026-05-15 - T014 archive-spec-kit-notes

Status: DONE

Modified files:
- `.agent/history/research/README.md`
- `.agent/history/research/spec-kit-analysis-20260515.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/STATE.md`
- `.agent/batches/ready/batch-014-archive-spec-kit-notes.md`
- `.agent/tasks/ready/T014-archive-spec-kit-notes.md`

Deleted files:
- `prompt.md`

Checks run:
- `git status --short`
- `git diff --stat`
- `git diff -- .agent/history/research/README.md .agent/history/research/spec-kit-analysis-20260515.md prompt.md`
- `git diff -- .agent/RUNLOG.md .agent/STATE.md`
- `git diff -- .agent/batches/ready/batch-014-archive-spec-kit-notes.md .agent/tasks/ready/T014-archive-spec-kit-notes.md`
- `git diff -- .agent/history/research/spec-kit-analysis-20260515.md .agent/RUNLOG.md`
- `Select-String -Path .agent/history/research/spec-kit-analysis-20260515.md -Pattern '^## 分项对比|^### 主问题|^\| 维度|^## 你的仓库目前'`
- `Test-Path prompt.md`
- `Test-Path .agent/history/research/spec-kit-analysis-20260515.md`
- `rg "Spec Kit|iota-agnt01|execution governance" .agent/history/research/spec-kit-analysis-20260515.md`

Result:
- Archived root `prompt.md` to `.agent/history/research/spec-kit-analysis-20260515.md`.
- Added `.agent/history/research/README.md`.
- Removed root `prompt.md`.
- Reformatted the archived Spec Kit comparison table into source-friendly sections.
- Updated `.agent/HANDOFF.md` with the T014 pause/resume snapshot.
- Did not implement Spec Kit integration or change active policy.

Notes:
- This research note is reference material only until a later task promotes decisions into active docs or policies.
- No checkpoint commit was created because the user requested an archive only.

### 2026-05-16 - unscoped git-policy hook request

Status: BLOCKED

Modified files:
- `.agent/BLOCKERS.md`
- `.agent/RUNLOG.md`

Checks run:
- `Get-Content .agent/RULES.md`
- `Get-Content .agent/STOP_CONDITIONS.md`
- `Get-Content .agent/policies/GIT_POLICY.md`
- `Get-Content .agent/SKILLS.md`
- `Get-Content .agent/AI_REVIEW.md`
- `Get-Content .agent/METAPLAN.md`
- `Get-Content .agent/INDEX.md`
- `Get-Content .agent/STATE.md`
- `Get-Content .agent/batches/ready/batch-014-archive-spec-kit-notes.md`
- `git status --short`

Result:
- Did not create a Git hook because the active batch is already `DONE` and there is no current task authorizing new hook or policy changes.
- Recorded the scope blocker in `.agent/BLOCKERS.md`.

Notes:
- A future task should explicitly decide whether the hook is repository-tracked under `.githooks/`, whether local `core.hooksPath` setup is allowed, and which Git policy checks must block staging or committing.

### 2026-05-16 - T015 enforce-git-policy-hooks

Status: DONE

Modified files:
- `.githooks/README.md`
- `.githooks/commit-msg`
- `.githooks/pre-commit`
- `.githooks/pre-push`
- `.agent/policies/GIT_POLICY.md`
- `.agent/BLOCKERS.md`
- `.agent/RUNLOG.md`
- `.agent/HANDOFF.md`
- `.agent/STATE.md`
- `.agent/reports/ai-review-20260516-batch-015.md`
- `.agent/batches/ready/batch-015-enforce-git-policy-hooks.md`
- `.agent/tasks/ready/T015-enforce-git-policy-hooks.md`

Checks run:
- `git config core.hooksPath .githooks`
- `git config core.hooksPath`
- `sh .githooks/pre-commit` failed because `sh` is not on the PowerShell PATH.
- `sh .githooks/commit-msg .git/COMMIT_EDITMSG` failed because `sh` is not on the PowerShell PATH.
- `Get-Command bash -ErrorAction SilentlyContinue`
- `Get-Command sh -ErrorAction SilentlyContinue`
- `where.exe git`
- `Test-Path D:\Git\bin\sh.exe`
- `Test-Path D:\Git\usr\bin\sh.exe`
- `Get-ChildItem D:\Git -Recurse -Filter sh.exe -ErrorAction SilentlyContinue`
- `D:\Git\bin\sh.exe .githooks/pre-commit`
- `D:\Git\bin\sh.exe .githooks/commit-msg .git/COMMIT_EDITMSG`
- `D:\Git\bin\sh.exe .githooks/pre-push` returned exit code 1 as expected.
- `git update-index --chmod=+x .githooks/pre-commit .githooks/commit-msg .githooks/pre-push`
- `git status --short`
- `git diff --stat`
- Created `.agent/reports/ai-review-20260516-batch-015.md`

Result:
- Added tracked `.githooks/` hook files for `pre-commit`, `commit-msg`, and `pre-push`.
- Updated `.agent/policies/GIT_POLICY.md` so accepting the policy includes activating `.githooks` via `git config core.hooksPath .githooks`.
- Activated `core.hooksPath` in the local repository.
- Marked the earlier unscoped Git hook blocker resolved by explicit T015 activation.
- Created batch AI review report with `pass-with-notes` outcome.
- Marked tracked Git hook files executable in the index before checkpoint commit.

Notes:
- No dependency installation or network access was used.
- No checkpoint commit was created in this step.
