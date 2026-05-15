# iota-agnt01

[中文](README.md) | [English](README.en.md)

> Agent more. Agency less.
> Less agency. More agent.

一个项目无关的 **meta agent** 模板，用来给真实项目生成可长期运行、可复查、可审计、可恢复的 `.agent/` 控制面。

## 这个仓库是什么

这个仓库不是业务项目模板，也不绑定任何技术栈。它适合被作为 `git submodule` 放进真正要开发的项目里，例如 weekend project 级别的小工具、桌面小应用、脚本工具或实验性原型。

它提供的是一套文件系统式 Agent Harness：不假设某个特定平台，也不把 Agent 当作可信主体，而是把 AI 的工作限制在一组可审计协议中：

- 任务必须拆成小颗粒度文件。
- 每轮运行必须绑定一个 batch。
- 每个任务必须声明 Scope、Success Criteria、Do Not、Fallback。
- Agent 遇到阻塞必须写入 `.agent/BLOCKERS.md`，而不是自由发挥。
- Agent 完成任务必须写入日志，并在满足策略时创建本地 checkpoint commit。
- Agent 可以把重复经验整理为 proposed skill，但不能自动启用。
- 每个 batch/checkpoint 后应生成 AI review 报告，供人类最终验收。
- 人类最终通过日志、阻塞、任务状态、commit 和 `git diff` 复查结果。

最终目标是让一个准备充分的小项目可以无人值守运行很久，理想状态是睡前启动、运行 8 小时、早上得到一个可复查的本地项目结果。当前模板把这个目标拆成规则、任务、批次、检查、日志、归档和本地 commit 机制；它不承诺任意项目都能立即 8 小时安全运行。

## 根目录约束

本仓库根目录尽量只保留项目无关入口和发布元数据：

```text
README.md
README.en.md
CHANGELOG.md
AGENTS.md
LICENSE
.agent/
```

所有 Agent 能力、协议、模板、任务队列、日志和复查文件都在 `.agent/` 目录下。

## 控制面组成

`.agent/` 中的核心文件定义运行约束、停止条件、批次、任务、日志、阻塞和复查流程。额外的 `CHECKS`、`DECISIONS`、`HANDOFF`、`UNATTENDED` 和 `policies/` 文件提供通用协议。

默认允许 Agent 在满足 `.agent/policies/GIT_POLICY.md` 审计条件后创建本地 checkpoint commit。默认仍然禁止 Agent 推送、安装依赖、联网、读取密钥、破坏性 git 操作或删除文件；只有 active batch 和 active task 明确授权时才可以越过默认限制。

## `.agent/` 目录结构

```text
.agent/
  RULES.md              # 运行权限和边界
  STOP_CONDITIONS.md    # 必须停止、阻塞或交给人类判断的条件
  AI_REVIEW.md          # batch/checkpoint 后的 AI 审查规则
  SKILLS.md             # 项目内 skill registry
  CHECKS.md             # 通用检查原则和失败记录格式
  METAPLAN.md           # 计划、任务、批次、日志和归档规则
  INDEX.md              # 控制面入口索引
  STATE.md              # 当前 batch、task 和最近进度
  RUNLOG.md             # 运行日志索引和近期摘要
  BLOCKERS.md           # 阻塞记录
  HANDOFF.md            # 中断恢复快照
  UNATTENDED.md         # 长时间无人值守运行协议
  DECISIONS.md          # 控制面决策记录
  tasks/                # inbox / ready / doing / done / blocked / archive / templates
  batches/              # ready / done / archive / templates
  skills/               # active / proposed / archive / templates
  logs/                 # 长日志分片和结构化运行记录
  reports/              # 人工复查报告
  policies/             # Git、C++ style 等可复用 policy
  prompts/              # 给 Codex / agent 的启动、拆分、运行、复查提示词
  schemas/              # task 和 batch 文件结构说明
```

## 最小使用流程

1. 在真实项目中把本仓库作为 submodule 引入，或复制本仓库的入口文件和 `.agent/` 控制面。
2. 让 Codex / agent 按本仓库说明生成目标项目自己的 `.agent/`。
3. 根据目标项目实际情况修改：
   - `AGENTS.md`
   - `.agent/RULES.md`
   - `.agent/METAPLAN.md`
   - `.agent/policies/GIT_POLICY.md`
   - `.agent/UNATTENDED.md`
   - `.agent/SKILLS.md`
   - `.agent/AI_REVIEW.md`
4. 把大目标写入 `.agent/tasks/inbox/`。
5. 用 `.agent/prompts/split-goal-into-tasks.md` 把大目标拆成 `ready/` 任务。
6. 用 `.agent/batches/templates/batch.template.md` 创建一轮 batch。
7. 把 `.agent/prompts/run-batch.md` 内容交给 Codex / agent，让它只执行当前 batch。
8. 执行后按以下顺序复查：

```bash
git status
git diff --stat
git diff
```

再阅读：

```text
.agent/RUNLOG.md
.agent/BLOCKERS.md
.agent/tasks/done/
.agent/tasks/blocked/
.agent/reports/
```

如果启用了本地 checkpoint commit，还应复查最近 commit：

```bash
git log --oneline -5
git show --stat HEAD
```

每个 batch 或 checkpoint 还应产出 AI review report，默认放在 `.agent/reports/`：

```text
ai-review-YYYYMMDD-<batch-or-run>.md
```

AI review 只负责发现风险，不代表验收通过。

## Skill 机制

项目内 skill 用来沉淀可复用工作流、工具经验和项目知识。它们放在 `.agent/skills/`，并由 `.agent/SKILLS.md` 记录状态。

- `active/`：已接受，可默认使用。
- `proposed/`：AI 自主整理或导入的候选 skill，不能默认使用。
- `archive/`：废弃、替换或历史 skill。
- `templates/`：skill 模板。

Agent 可以在任务 scope 允许时创建 proposed skill。Proposed skill 必须经过 AI review 和人类接受后，才能进入 `active/`。

## 无人值守目标

长时间无人值守运行的推荐起点是：

- `conservative`
- `batch-driven`
- 每个可验证 checkpoint 后创建本地 commit
- 遇到 stop condition 立即记录并停止或转入 blocked

8 小时无人值守运行需要额外满足 readiness gate：任务链已经 decision-complete、检查命令明确、失败阈值明确、commit cadence 明确、日志归档机制可用、工作区没有会污染提交边界的未知改动。

## 文件体积与归档

这个 Harness 仍然以文件为界面，所以主文件应保持可读。`RUNLOG.md`、计划、历史、TODO 这类长期增长文件采用 800-1000 行软上限：

- 主文件只保留索引、摘要和最近入口。
- 长记录按日期、batch 或 run id 分片到 `.agent/logs/`、`.agent/reports/` 或后续历史目录。
- 分片文件也应保持可复查，避免把不可读的长上下文转移到另一个单文件。

## 未来方向

当前实现是文件系统协议：简单、透明、容易在任意项目中复制和复查。未来可以在不改变审计原则的前提下增加更 Harness 化的 bootstrap、runner 或 dashboard，但 v1 不先引入脚本或平台依赖。

## 核心原则

AI 可以执行，但不能自证可信。
Agent 的输出默认是不可信产物，必须经过任务协议、日志、阻塞记录、本地 commit、diff 和人工复查。
