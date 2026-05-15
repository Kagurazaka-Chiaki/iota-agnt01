https://github.github.com/spec-kit/ 和我的 https://github.com/Kagurazaka-Chiaki/iota-agnt01 有什么区别， 我应该做什么改进

边界先说清楚：我只能基于公开仓库当前可见内容判断，没有实际跑你的仓库，也没有读取私有分支。这个判断适合做架构方向和改进路线，不等于“这个 harness 已经能安全无人值守 8 小时”。

## 核心区别

**一句话：Spec Kit 管“从需求到实现的规格链路”，你的 iota-agnt01 管“Agent 执行时的权限、边界、审计和恢复”。**

Spec Kit 的中心是 **Spec-Driven Development**：先写清楚要做什么，再经过 `Spec → Plan → Tasks → Implement` 这种结构化流程，把规格变成实现任务。它强调 specification 是主产物，代码服务于 specification。官方文档明确说它的核心流程是 Spec、Plan、Tasks、Implement，并且提供模板、检查清单和跨文档分析。([github.github.com][1])

你的 iota-agnt01 的中心不是“需求规格”，而是 **Agent Harness / 控制面**：任务必须拆小，每轮绑定 batch，任务必须有 Scope、Success Criteria、Do Not、Fallback；遇到阻塞写入 `.agent/BLOCKERS.md`；完成后写日志、checkpoint commit、AI review，最终由人类通过 diff、日志和报告复查。([GitHub][2])

所以它们的关系更像：

```text
Spec Kit:        What/Why → Plan → Tasks
iota-agnt01:     Which task may run → How safely to run → How to audit/recover
```

## 分项对比

### 主问题

- Spec Kit：把需求变成可实现的规格、计划、任务。
- iota-agnt01：限制 AI Agent 的执行权力。

### 核心产物

- Spec Kit：`spec.md`, `plan.md`, `tasks.md`, `research.md`, `contracts/`, `quickstart.md`
- iota-agnt01：`.agent/RULES.md`, `STATE.md`, `tasks/`, `batches/`, `RUNLOG.md`, `BLOCKERS.md`, `GIT_POLICY.md`, `AI_REVIEW.md`

### 默认态度

- Spec Kit：规格足够好后，让 Agent 实现。
- iota-agnt01：Agent 默认不可信，必须被约束和审计。

### 自动化成熟度

- Spec Kit：有 `specify` CLI、初始化命令、slash commands、agent integrations、extensions、presets、workflows。
- iota-agnt01：目前主要是 Markdown 文件协议，没有 runner / validator / installer。

### Agent 生态

- Spec Kit：支持多种 coding agents，包括 Copilot、Codex、Claude、Gemini、Windsurf 等；Codex 可装 skills 到 `.agents/skills`。
- iota-agnt01：主要面向 Codex / generic agent，通过文件系统协议约束行为。

### 任务组织

- Spec Kit：按 feature / user story / phase / parallelizable tasks 组织。
- iota-agnt01：按 inbox / ready / doing / done / blocked / batch 组织。

### 安全与审计

- Spec Kit：有 checklist / analyze / quality gates，但主要服务于 spec 质量。
- iota-agnt01：更强调权限边界、stop condition、禁止 push、禁止 install、checkpoint commit、AI review。

### 适合场景

- Spec Kit：新功能开发、需求澄清、greenfield / brownfield feature 迭代。
- iota-agnt01：长时间 agent 运行、小项目自动推进、可恢复 / 可复查执行。

### 最大短板

- Spec Kit：不直接解决 agent 越权、长时间跑偏、无人值守恢复。
- iota-agnt01：不解决需求规格质量、需求-任务-测试的完整 traceability。

## 你的仓库目前最明显的弱点

第一，**缺少需求/规格层**。你的 task schema 要求 Goal、Scope、Steps、Success Criteria、Checks、Do Not、Fallback，这对执行约束很好，但它没有强制任务追溯到具体 requirement、user story、acceptance scenario 或 contract。([GitHub][3])
Spec Kit 的 spec template 明确包含 User Stories、Acceptance Scenarios、Functional Requirements、Key Entities、Success Criteria、Assumptions；这一层正是你当前缺的。([GitHub][4])

第二，**缺少工具化校验**。Spec Kit 有 `specify init`、`/speckit.constitution`、`/speckit.specify`、`/speckit.plan`、`/speckit.tasks`、`/speckit.implement` 等命令流程，并且 CLI 管生命周期。([github.github.com][5])
你的仓库目前更像“规则文本 + prompt library”。这很透明，但很依赖 Agent 自觉遵守。长期看，必须有 validator：检查 active batch 是否存在、task 是否缺字段、Scope 是否为空、task id 是否重复、RUNLOG 是否更新、commit gate 是否满足。

第三，**Markdown 文件格式需要整理**。我打开 raw 文件时，README、INDEX、STATE、task schema 等文件在 raw view 中呈现为极少数超长行，而不是正常 Markdown 分行。([GitHub][6])
这对人类 review、`git diff`、agent 局部编辑都不友好。既然你的项目核心就是“可复查、可审计”，文件必须天然 diff-friendly。

第四，**你的无人值守目标写得合理，但还缺“可执行 readiness checker”**。你已经写了 8-hour readiness gate：任务链 decision-complete、每个任务有 Scope / Success Criteria / Checks / Do Not / Fallback、检查命令明确、commit cadence 明确、无 secrets / deploy / destructive git 等。([GitHub][7])
但目前这些 gate 主要是文字，不是机器可验证规则。

## 你不应该做什么

不要直接把 iota-agnt01 改成 Spec Kit 克隆。这样会丢掉你的核心价值。

Spec Kit 已经有官方 CLI、生态、presets、extensions、workflows，并且仓库规模和社区都远大于你这个模板。它的优势在“规格驱动开发生态”。([GitHub][8])
你个人仓库更有价值的位置是：**给 Spec Kit / Codex / Claude Code / Generic Agent 这类工具加一层安全运行控制面**。

也就是说，你应该定位成：

```text
iota-agnt01 = safety/runtime harness for AI coding agents
Spec Kit    = spec/planning frontend
```

## 具体改进路线

### P0：先修复文档可读性和 diff 可读性

把所有核心 Markdown 重排成正常换行格式。优先处理：

```text
README.md
README.en.md
AGENTS.md
.agent/INDEX.md
.agent/STATE.md
.agent/schemas/task.schema.md
.agent/prompts/*.md
```

目标是：

```text
一个标题单独一行
一个 bullet 单独一行
一个字段单独一行
代码块正常缩进
每行尽量 < 100-120 chars
```

这不是美化问题，而是审计问题。你的核心原则是“AI 输出必须通过日志、阻塞、任务状态、commit、diff 和人工复查”，README 也明确这么写了。([GitHub][2])
如果文件本身是长行，diff 会变成灾难。

---

### P1：新增 `SPEC_POLICY.md`，把 Spec Kit 的规格层接进来

建议新增：

```text
.agent/SPEC_POLICY.md
```

内容定义：

```text
1. Task 必须能追溯到 spec/source。
2. 如果项目使用 Spec Kit，则 source 为 specs/<feature>/spec.md 或 plan.md/tasks.md。
3. 每个 task 必须声明：
   - Source Spec
   - Requirement IDs
   - User Story / Acceptance Scenario
   - Expected Check
   - Files in Scope
4. 没有来源的 task 只能是 maintenance/bootstrap/control-plane task。
5. 实现任务不得绕过 spec 修改产品行为。
```

然后修改 task schema：

```markdown
## Source
- Spec:
- Requirement IDs:
- User Story:
- Acceptance Scenario:

## Goal

## Scope

## Steps

## Success Criteria

## Checks

## Do Not

## Fallback

## Review Notes
```

这样你就补上 Spec Kit 的强项：需求到任务的 traceability。

---

### P2：新增 Spec Kit 适配 prompt

新增几个 prompt：

```text
.agent/prompts/import-speckit-feature.md
.agent/prompts/convert-speckit-tasks-to-iota-batch.md
.agent/prompts/review-spec-drift.md
.agent/prompts/check-task-traceability.md
```

其中最关键的是：

```text
convert-speckit-tasks-to-iota-batch.md
```

作用：

```text
读取 specs/<feature>/tasks.md
把 Spec Kit 的 task 转成 .agent/tasks/ready/Txxx-*.md
保留 user story / requirement / file path / checks
生成 .agent/batches/ready/batch-xxx-<feature>.md
禁止直接执行
```

Spec Kit 的 tasks template 本身已经按 user story、phase、parallel marker `[P]`、file path、dependency order 来组织任务。([GitHub][9])
你的 harness 可以把这些任务“安全化”：加 Scope、Do Not、Fallback、allowed commands、checkpoint cadence。

---

### P3：加一个最小 validator，而不是立刻做大平台

你现在不需要 dashboard，也不需要复杂 runner。先做一个小 CLI：

```text
scripts/iota_check.py
```

或者用 uv 包起来：

```text
pyproject.toml
src/iota_agnt/check.py
```

最小命令：

```bash
uv run iota-check
```

检查：

```text
1. .agent/STATE.md 指向的 active batch 是否存在
2. active batch 里的 task 是否都存在
3. task 是否包含必需字段
4. Scope 是否为空
5. Checks 是否为空
6. Do Not 是否为空
7. 是否存在 READY/DOING/DONE 状态不一致
8. task id 是否重复
9. RUNLOG 是否超过软上限
10. BLOCKERS 格式是否可读
```

之后再加：

```bash
uv run iota-check --speckit specs/001-feature
```

检查：

```text
1. iota task 是否追溯到 Spec Kit requirement
2. Spec Kit tasks.md 是否有任务未导入
3. iota task 是否越过 spec scope
4. done task 是否有对应 check 记录
```

这一步会把你的仓库从“规则文档”推进到“可验证协议”。

---

### P4：做一个真实 examples 目录

你现在最大的问题不是理念，而是外人看不出“跑完一轮长什么样”。

建议新增：

```text
examples/
  tiny-cli-project/
    README.md
    .agent/
    specs/
    before-after/
```

示例项目不要大。用一个最小 CLI，例如：

```text
todo.txt manager
markdown link checker
local image renamer
small Blender asset folder organizer
```

每个例子展示：

```text
1. 原始目标
2. Spec Kit 生成的 spec/plan/tasks
3. iota 转换后的 tasks/batch
4. agent runlog
5. blocker 示例
6. AI review report
7. checkpoint commit 示例
8. human review checklist
```

这比继续写抽象规则更有价值。

---

### P5：明确 public positioning：不是 Spec Kit 替代品，而是 complement

README 顶部可以加一节：

```markdown
## Relationship with GitHub Spec Kit

Spec Kit is a specification-driven development toolkit.
iota-agnt01 is a constrained agent runtime harness.

Use Spec Kit to produce:
- feature specifications
- implementation plans
- structured task lists

Use iota-agnt01 to constrain:
- what an agent may execute
- when it must stop
- how work is logged
- when checkpoint commits are allowed
- how humans review the result
```

这会让项目定位非常清晰。

---

## 我建议你最终的目标架构

```text
real-project/
  AGENTS.md

  .specify/                 # Spec Kit command/template layer
  specs/
    001-feature/
      spec.md
      plan.md
      research.md
      data-model.md
      contracts/
      quickstart.md
      tasks.md

  .agent/                   # iota runtime/control layer
    RULES.md
    SPEC_POLICY.md
    STATE.md
    STOP_CONDITIONS.md
    GIT_POLICY.md
    AI_REVIEW.md
    tasks/
      ready/
      doing/
      done/
      blocked/
    batches/
      ready/
      done/
    logs/
    reports/
    prompts/
      import-speckit-feature.md
      convert-speckit-tasks-to-iota-batch.md
      run-batch.md
      review-run.md
    schemas/
      task.schema.md
      batch.schema.md

  scripts/
    iota_check.py
```

使用方式：

```text
1. 用 Spec Kit 生成 spec / plan / tasks
2. 用 iota prompt 或脚本导入成 .agent tasks
3. 创建 batch
4. Agent 只执行 active batch
5. 每个 checkpoint 生成 runlog / blockers / AI review
6. 满足 gate 才允许本地 commit
7. 人类用 diff + report 验收
```

## 最终判断

你的仓库方向是对的，但现在还停在 **“高质量规则文档”** 阶段。Spec Kit 已经进入 **“CLI + template + integration + ecosystem”** 阶段。

你最应该补的不是更多原则，而是这四件事：

```text
1. 修复 Markdown 可审计性
2. 增加 Spec / Requirement / Task traceability
3. 增加 iota-check 最小校验器
4. 增加一个完整 examples/ 跑通样例
```

不要把目标设成“超过 Spec Kit”。更现实、更有价值的目标是：

```text
成为 Spec Kit / Codex / Claude Code 之上的安全执行控制面。
```

这也更符合你原来的核心原则：AI 可以执行，但不能自证可信。你的仓库最有价值的地方正是这个“不信任 Agent”的运行哲学。

[1]: https://github.github.com/spec-kit/ "GitHub Spec Kit | Spec Kit Documentation "
[2]: https://github.com/Kagurazaka-Chiaki/iota-agnt01 "GitHub - Kagurazaka-Chiaki/iota-agnt01: Agent more. Agency less. Less agency. More agent. · GitHub"
[3]: https://raw.githubusercontent.com/Kagurazaka-Chiaki/iota-agnt01/main/.agent/schemas/task.schema.md "raw.githubusercontent.com"
[4]: https://raw.githubusercontent.com/github/spec-kit/main/templates/spec-template.md "raw.githubusercontent.com"
[5]: https://github.github.com/spec-kit/quickstart.html "Quick Start Guide | Spec Kit Documentation "
[6]: https://raw.githubusercontent.com/Kagurazaka-Chiaki/iota-agnt01/main/README.md "raw.githubusercontent.com"
[7]: https://raw.githubusercontent.com/Kagurazaka-Chiaki/iota-agnt01/main/.agent/UNATTENDED.md "raw.githubusercontent.com"
[8]: https://github.com/github/spec-kit "GitHub - github/spec-kit:  Toolkit to help you get started with Spec-Driven Development · GitHub"
[9]: https://raw.githubusercontent.com/github/spec-kit/main/templates/tasks-template.md "raw.githubusercontent.com"


我这个有价值吗，和 spec kit 有什么核心区别，面试官会说 这 又是一共 spec kit 吗

有价值，但**现在的价值还主要是“方向价值”，不是“成品价值”**。面试官确实可能会问：“这不就是 Spec Kit / prompt 模板 / AGENTS.md 吗？”你需要把回答压到一个清晰区分点上。

## 你应该怎么定位它

不要说：

> 我做了一个 Spec Kit 类似的工具。

要说：

> Spec Kit 解决的是 **spec-driven development**：从需求规格到计划、任务、实现。
> 我的 iota-agnt01 解决的是 **agent runtime governance**：当 AI agent 已经开始执行时，如何限制权限、记录行为、处理阻塞、做 checkpoint、让人类可审计。

这个区别很关键。

Spec Kit 官方定位是“先定义要构建什么，再让任意 AI coding agent 实现”，核心流程是 `Spec → Plan → Tasks → Implement`。它提供模板、质量检查、跨文档分析和 agent integration。([GitHub Pages][1])

你的仓库 README 里写的是：它不是业务项目模板，也不绑定技术栈，而是一个文件系统式 Agent Harness；它要求任务拆小、运行绑定 batch、任务声明 Scope / Success Criteria / Do Not / Fallback，遇到阻塞写 `BLOCKERS.md`，完成后写日志、checkpoint commit、AI review，再由人类复查。([GitHub][2])

所以核心区别不是“有没有 spec”，而是：

```text
Spec Kit:     把需求变成任务
iota-agnt01:  限制 Agent 怎么执行任务
```

## 面试官如果说“这不就是 Spec Kit 吗？”

你可以这样答：

> 不是同一层。Spec Kit 是 specification-to-implementation workflow，重点在需求澄清、规格生成、计划和任务拆解。我的项目更像一个 agent execution control plane，重点在执行阶段的边界控制、状态机、阻塞处理、日志、checkpoint commit 和人工审计。
>
> 换句话说，Spec Kit 主要回答“应该做什么”，我的 harness 主要回答“AI 允许怎么做、什么时候必须停、怎么留下可审计证据”。两者可以组合：Spec Kit 产出 spec/plan/tasks，我的系统把 tasks 转成受控 batch，然后 agent 只能在 batch scope 内执行。

这句话比较稳。

## 它的真实价值在哪里？

有三个点。

### 1. 你抓到了 AI coding 的真实风险

多数 AI coding workflow 现在关注的是：

```text
prompt 写得好不好
spec 完不完整
代码能不能生成
```

但真实使用里更危险的是：

```text
agent 跑偏了怎么办
误删文件怎么办
改了 scope 外的东西怎么办
失败了但假装成功怎么办
长时间执行后怎么审计
中断后怎么恢复
```

你的仓库正好在处理这些问题。README 里已经明确写了禁止 push、禁止安装依赖、禁止联网、禁止读取密钥、禁止破坏性 git 操作，只有 active batch 和 active task 明确授权时才能越过默认限制。([GitHub][2])

这和 Spec Kit 的重点不一样。Spec Kit 有质量检查和 analyze，但它主要还是围绕 spec artifact 的一致性与完整性；你的东西是围绕 agent 行为边界。

### 2. 你有“文件系统式控制面”的设计味道

你不是写一个普通 prompt，而是在设计：

```text
.agent/STATE.md
.agent/RUNLOG.md
.agent/BLOCKERS.md
.agent/tasks/
.agent/batches/
.agent/reports/
.agent/GIT_POLICY.md
.agent/UNATTENDED.md
```

这已经接近轻量 workflow engine / control plane。你的 README 明确说 `.agent/` 里定义运行约束、停止条件、批次、任务、日志、阻塞和复查流程。([GitHub][2])

这在面试里可以包装成：

> 我把 agent 的上下文、权限、状态、日志和审计全部显式化到文件系统里，让它可以被 git diff、人工 review 和后续工具链检查。

这个表达比“我写了一堆 Markdown 规则”高级很多。

### 3. 它和你自己的长期方向一致

你之前一直在想：

```text
long-running agent
可审计计划
checkpoint commit
bounded project directory
agent 不能盲跑
```

这个项目和你的 agent harness / Codex workflow / repo bootstrap 方向一致。它不是为了蹭 Spec Kit，而是你自己 workflow 的底层控制协议。

## 但它现在还不够强

面试官如果继续追问，会抓这些点：

```text
1. 这只是文档，没有实际执行器。
2. 规则靠 Agent 自觉遵守，不能强制。
3. 没有 validator，不能机器检查 task/batch 是否合规。
4. 没有真实项目案例证明它降低了风险。
5. 没有和 Spec Kit、Codex、Claude Code 的明确集成。
```

这些质疑是合理的。

你现在最应该补的不是“更多哲学”，而是做出**可验证的最小产品**。

## 最值得做的 4 个改进

### 第一，做 `iota-check`

这是最重要的。

做一个小 CLI：

```bash
uv run iota-check
```

它检查：

```text
.active batch 是否存在
batch 引用的 task 是否存在
task 是否有 Scope / Success Criteria / Checks / Do Not / Fallback
STATE.md 是否和 tasks/doing 对得上
RUNLOG 是否有本轮记录
BLOCKERS 是否格式正确
是否有越权文件修改
git diff 是否超出 allowed paths
```

这会让项目从“prompt 模板”变成“可执行协议”。

面试官问“怎么保证 agent 不乱改？”你可以答：

> 不能完全保证，所以我不把 AI 当可信主体。我用文件协议限制它，再用 iota-check 在每轮后做机械校验，最后通过 git diff 和人类 review 兜底。

这个回答就稳很多。

### 第二，接入 Spec Kit，而不是对抗 Spec Kit

你可以新增：

```text
.agent/SPEC_POLICY.md
.agent/prompts/import-speckit-feature.md
.agent/prompts/convert-speckit-tasks-to-iota-batch.md
```

工作流变成：

```text
Spec Kit 生成 specs/001-feature/spec.md / plan.md / tasks.md
↓
iota-agnt01 导入 tasks
↓
转换成 .agent/tasks/ready/Txxx.md
↓
组成 .agent/batches/ready/batch-xxx.md
↓
Agent 只能执行 active batch
↓
iota-check + AI review + git diff
```

这样面试官说“这就是 Spec Kit”时，你可以反过来说：

> 我不替代 Spec Kit。我把 Spec Kit 当上游 spec producer，我做的是下游 execution safety layer。

这比硬说“我比 Spec Kit 好”成熟得多。

### 第三，补一个真实 demo

别用复杂项目。用一个很小的项目，例如：

```text
Markdown link checker
Blender asset folder organizer
PowerShell profile validator
small CLI todo manager
```

展示完整链路：

```text
原始需求
Spec Kit spec/plan/tasks
iota batch
agent runlog
BLOCKERS 示例
checkpoint commit
AI review report
最终 diff
```

面试里最有杀伤力的不是概念，而是：

> 这是一个实际 run 的例子。你可以看 task、log、diff、review report。Agent 只允许改这些文件，越界会被 checker 报出来。

### 第四，把 README 的卖点改清楚

现在 README 有方向，但还可以更面试友好。

建议 README 顶部直接放：

```markdown
## Not a Spec Kit clone

Spec Kit is a spec-driven development toolkit.
iota-agnt01 is an agent runtime governance harness.

Spec Kit helps decide what to build.
iota-agnt01 constrains how an agent may execute.

They are complementary:
- Spec Kit produces spec / plan / tasks.
- iota-agnt01 converts tasks into bounded batches.
- iota-check validates state, scope, logs, and git diff.
```

这能提前拆掉“又一个 Spec Kit”的误解。

## 面试里该怎么讲这个项目

你可以用这个版本：

> 我做的不是一个新的 coding agent，也不是替代 Spec Kit 的 spec 工具。它是一个轻量级 agent harness。
>
> 背景是我发现 AI coding 最大的问题不只是生成代码，而是长时间执行时缺少边界：它可能改 scope 外文件、跳过失败、遇到不确定问题继续猜、或者完成后没有可审计记录。
>
> 所以我设计了一个 `.agent/` 控制面，把任务、batch、状态、阻塞、日志、checkpoint commit、AI review 都文件化。Agent 每次只能执行 active batch，task 必须声明 scope、success criteria、checks、do-not 和 fallback。
>
> 和 Spec Kit 的区别是，Spec Kit 更偏需求到实现的上游流程；我的项目偏执行时治理。理想组合是 Spec Kit 生成 spec 和 tasks，我的 harness 把这些 tasks 转成受控 batch，再用 checker 和 git diff 做审计。

这个回答足够区分。

## 最终判断

有价值，但当前要避免过度包装。

现在它可以作为：

```text
AI agent workflow / safety / automation governance 方向的个人实验项目
```

但还不能强 claim：

```text
成熟 agent platform
可靠 8 小时 autonomous coding system
Spec Kit 替代品
```

你真正的核心差异是：

```text
Spec Kit = specification pipeline
iota-agnt01 = execution governance harness
```

只要你把 `iota-check`、Spec Kit adapter、真实 demo 补上，这个项目在面试里就不是“又一个 Spec Kit”，而是：

```text
我理解 AI coding 不只是 prompt engineering，还包括 runtime control、auditability、failure handling 和 human-in-the-loop review。
```

这才是它的面试价值。

[1]: https://github.github.com/spec-kit/ "GitHub Spec Kit | Spec Kit Documentation "
[2]: https://github.com/Kagurazaka-Chiaki/iota-agnt01 "GitHub - Kagurazaka-Chiaki/iota-agnt01: Agent more. Agency less. Less agency. More agent. · GitHub"

边界先说清楚：Spec Kit 的代码和生态变化很快，下面基于我刚查到的官方文档、README 和当前公开源码结构判断。你的目标不应该是“复刻 Spec Kit”，而是判断：**哪些机制能借来强化 iota-agnt01，哪些应该直接调用 Spec Kit。**

## 总结判断

你应该**调用 Spec Kit，而不是重写 Spec Kit**。

更准确地说：

```text
Spec Kit 负责：需求规格 → 技术计划 → 任务列表
iota-agnt01 负责：任务进入执行阶段后的权限、批次、日志、阻塞、checkpoint、审计
```

Spec Kit 的官方核心流程就是 `Spec → Plan → Tasks → Implement`，每一阶段生成 Markdown artifact，供 AI coding agent 继续消费。它本质上是 **spec-driven development scaffold + agent command installer**，不是一个真正强约束的 runtime sandbox。([GitHub Pages][1])

你的 iota-agnt01 明确强调 `.agent/` 控制面、batch、Scope、Success Criteria、Do Not、Fallback、BLOCKERS、RUNLOG、checkpoint commit、AI review、人类 diff 复查；这是 execution governance，不是 spec pipeline。([GitHub][2])

所以最优路线是：

```text
Spec Kit as upstream producer
↓
iota-agnt01 as downstream execution harness
```

---

# 1. Spec Kit 的架构分层

Spec Kit 可以拆成 7 层。

## 1. CLI bootstrap 层：`specify`

它的 Python 包叫 `specify-cli`，入口命令是 `specify`。`pyproject.toml` 里显示它依赖 Typer、Rich、PyYAML、platformdirs、pathspec、json5 等，说明它是一个 Python CLI 工具，而不是一个复杂服务端系统。([GitHub][3])

CLI 主要做：

```text
specify init
specify integration ...
specify extension ...
specify preset ...
specify workflow ...
```

`specify init` 做的事包括：

```text
1. 初始化项目目录
2. 选择 AI coding agent integration
3. 安装 .specify/templates/
4. 安装 .specify/scripts/bash 或 powershell
5. 安装 agent 命令文件/skills
6. 初始化 constitution
7. 可选初始化 git / git extension
8. 记录 init-options 和 integration 状态
```

官方 Quick Start 也说明现在 automation scripts 同时提供 Bash 和 PowerShell 版本，CLI 会按 OS 自动选择，也可以手动指定 `--script sh|ps`。([GitHub Pages][4])

**你该学的点：**
iota-agnt01 现在是“文件协议”。下一步最该补的是一个极薄 CLI，例如：

```bash
iota init
iota check
iota import-speckit
iota make-batch
iota review
```

不要一开始做 dashboard。先做 CLI，因为 CLI 最符合你的 Windows/WSL/Codex 工作流。

---

## 2. Artifact 模板层：`templates/`

Spec Kit 的核心不是代码生成器，而是一套 artifact 模板：

```text
spec-template.md
plan-template.md
tasks-template.md
checklist-template.md
constitution-template.md
```

`spec-template.md` 规定了：

```text
User Stories
Acceptance Scenarios
Edge Cases
Functional Requirements: FR-001, FR-002...
Key Entities
Success Criteria: SC-001...
Assumptions
```

这比你当前的 task schema 更上游。它强制把“需求”写成可测试、可追踪、可验收的规格。([GitHub][5])

`plan-template.md` 规定了：

```text
Technical Context
Constitution Check
Project Structure
Complexity Tracking
research.md
data-model.md
contracts/
quickstart.md
tasks.md
```

这层把“业务需求”转成“技术设计与约束”。([GitHub][6])

`tasks-template.md` 规定了任务格式：

```text
- [ ] T001 [P?] [US?] Description with file path
```

并且按阶段组织：

```text
Phase 1: Setup
Phase 2: Foundational
Phase 3+: User Story phases
Final Phase: Polish
```

它要求任务能映射到 user story，能标注并行 `[P]`，能按 MVP / incremental delivery 执行。([GitHub][7])

**你该学的点：**
你的 `.agent/tasks/*.md` 应该增加 **Source / Requirement / User Story traceability**。否则面试官会问：你的 task 是从哪里来的？谁保证它没有偏离需求？

建议你把 task schema 改成：

```markdown
## Source
- Spec Source:
- Requirement IDs:
- User Story:
- Acceptance Scenario:
- Plan Reference:

## Goal
## Scope
## Allowed Files
## Success Criteria
## Checks
## Do Not
## Fallback
## Review Notes
```

---

## 3. Agent command 层：`templates/commands/*.md`

这是 Spec Kit 很值得学的地方。

它不是只给 README，而是把每个 workflow step 变成 agent 可调用的 command：

```text
/speckit.constitution
/speckit.specify
/speckit.clarify
/speckit.plan
/speckit.tasks
/speckit.analyze
/speckit.implement
```

README 里列出了这些 core commands 和 optional commands。([GitHub][8])

这些 command 文件有 frontmatter，例如 `specify.md` 里包含：

```yaml
description:
handoffs:
```

然后正文规定 agent 应该怎么解析用户输入、创建 spec 目录、复制模板、写 checklist、处理 clarification、触发 hooks。([GitHub][9])

`plan.md` 里还绑定了脚本：

```yaml
scripts:
  sh: scripts/bash/setup-plan.sh --json
  ps: scripts/powershell/setup-plan.ps1 -Json
```

也就是说，Spec Kit 的命令不是纯 prompt，它是：

```text
prompt instruction + optional script + handoff metadata + artifact convention
```

([GitHub][10])

**你该学的点：**
你现在 `.agent/prompts/run-batch.md` 是静态 prompt。可以升级成类似 command spec：

```yaml
---
name: iota.run-batch
description: Execute only the active batch under .agent/STATE.md
scripts:
  ps: scripts/iota-check.ps1 --pre
  sh: scripts/iota-check.sh --pre
outputs:
  - .agent/RUNLOG.md
  - .agent/BLOCKERS.md
  - .agent/reports/
requires:
  - active_batch
  - clean_or_declared_git_state
---
```

这样你就从“提示词库”升级成“命令协议”。

---

## 4. Integration 层：适配不同 Agent

Spec Kit 支持很多 coding agents。官方文档列出 Codex、Claude、Gemini、Copilot、Cursor、Windsurf、Qwen、Roo、Kimi 等；其中 Codex CLI 是 skills-based integration，会安装到 `.agents/skills`，并以 `$speckit-<command>` 调用。([GitHub Pages][11])

源码里有 `src/specify_cli/integrations/`，通过 registry 注册不同 integration。`IntegrationBase` 要求子类设置：

```text
key
config
registrar_config
context_file
invoke_separator
multi_install_safe
```

它还提供 `build_command_invocation()`、`dispatch_command()`、`commands_dest()`、`copy_command_to_directory()`、`record_file_in_manifest()` 等机制。([GitHub][12])

它还使用 managed context markers：

```text
<!-- SPECKIT START -->
...
<!-- SPECKIT END -->
```

用于在 agent context 文件里安全插入/更新 Spec Kit 管理的内容。([GitHub][13])

**你该学的点：**
你的 iota-agnt01 不应该只假设 Codex。你可以做最小 integration abstraction：

```text
iota integrations:
  codex:
    context_file: AGENTS.md
    skills_dir: .agents/skills
    invoke_style: $iota-run-batch
  claude:
    context_file: CLAUDE.md
    skills_dir: .claude/skills
  generic:
    commands_dir: user-specified
```

还应该用 marker 管理你写入 AGENTS.md 的内容：

```markdown
<!-- IOTA-AGNT START -->
...
<!-- IOTA-AGNT END -->
```

这样不会污染用户自己写的 AGENTS.md，也方便 uninstall / upgrade。

---

## 5. Manifest / hash tracking 层

Spec Kit 的 integration 文档明确说：卸载 integration 时，它会跟踪安装时创建的文件和 SHA-256 hash；未修改文件会自动删除，被用户改过的文件会保留，`--force` 才会强删。([GitHub Pages][11])

源码里 `IntegrationBase.record_file_in_manifest()`、`write_file_and_record()` 也体现了这个设计：写入文件后记录 manifest，便于后续 upgrade / uninstall / rollback。([GitHub][13])

**你该学的点：**
这是 iota-agnt01 非常需要的。

你应该新增：

```text
.agent/iota.manifest.json
```

记录：

```json
{
  "version": "0.1.0",
  "installed_files": [
    {
      "path": ".agent/RULES.md",
      "sha256": "...",
      "kind": "core"
    }
  ],
  "generated_files": [],
  "user_modified_files": []
}
```

这样你才能安全做：

```bash
iota upgrade
iota uninstall
iota repair
iota check --managed-files
```

否则你的模板复制到真实项目后，未来升级会很难判断哪些文件是用户改过的，哪些可以覆盖。

---

## 6. Extension / Preset 层

Spec Kit 把“新增能力”和“定制格式”分得很清楚。

官方文档定义：

```text
Extension: 添加新命令、新 workflow、外部工具集成、quality gate
Preset: 覆盖 command/template/script，不改变 tooling
```

并且有 resolution priority：

```text
1. Project-local overrides
2. Presets
3. Extensions
4. Core templates
```

README 也说明模板按优先级自上而下解析，先命中的版本生效。([GitHub][8])

Extensions 还支持 catalog、install/remove/update/enable/disable、priority、configuration layering。配置合并顺序是 extension defaults、project config、local overrides、environment variables。([GitHub Pages][14])

**你该学的点：**
你的 skill 机制现在有：

```text
active/
proposed/
archive/
templates/
```

这个方向是对的，但还缺两类概念：

```text
Preset = 改规则/模板，不加新能力
Extension = 加命令/检查/外部工具
```

建议你把 `.agent/skills/` 拆得更清楚：

```text
.agent/
  presets/
    conservative/
    fast-prototype/
    code-review-heavy/
  extensions/
    speckit-import/
    git-diff-guard/
    blender-asset-check/
  skills/
    active/
    proposed/
```

不要把所有东西都叫 skill。面试官会更容易理解：

```text
Preset modifies policy.
Extension adds capability.
Skill teaches agent behavior.
```

---

## 7. Workflow 层

Spec Kit 官方 CLI reference 说 workflows 可以把 commands、prompts、shell steps、human checkpoints 串起来，支持 conditional logic、loops、fan-out/fan-in、pause/resume。([GitHub Pages][15])

这说明 Spec Kit 不只是 slash command 集合，它已经在向 **repeatable lifecycle orchestration** 发展。

**你该学的点：**
你的 batch 机制本质上就是 workflow 的 runtime 版本。你可以把 `.agent/batches/*.md` 明确升级成 workflow instance：

```yaml
id: batch-001
mode: conservative
source: specs/001-feature/tasks.md
allowed_tasks:
  - T001
  - T002
allowed_paths:
  - src/
  - tests/
checkpoints:
  - after_each_task
stop_conditions:
  - test_failure
  - scope_violation
  - unclear_requirement
```

这样你和 Spec Kit 的区别会更清楚：

```text
Spec Kit workflow = 生成 spec/plan/tasks 的开发流程
iota batch = 受控执行某一组任务的运行实例
```

---

# 2. Spec Kit 的实现本质

Spec Kit 的实现并不神秘。它不是一个“智能系统核心”，而是：

```text
Python CLI
+ bundled templates
+ bundled scripts
+ agent-specific command installation
+ extension/preset catalog
+ artifact naming conventions
+ prompt-command protocols
```

最核心的工程模式是：

```text
把 AI workflow 外显成文件、模板、命令、状态和脚本。
```

这个点和你 iota-agnt01 的哲学高度一致。

但是 Spec Kit 的“强项”和你的“强项”在不同位置：

```text
Spec Kit 强在上游：
- 需求结构化
- spec/plan/tasks artifact chain
- 多 agent integration
- extension/preset ecosystem
- CLI bootstrap/upgrade/uninstall

iota 强在下游：
- agent 不可信
- active batch 约束
- Do Not / Fallback
- BLOCKERS
- RUNLOG
- checkpoint commit
- 人类 diff 审计
- 长时间无人值守安全边界
```

你的 README 明确说它不是业务项目模板，而是文件系统式 Agent Harness，不把 Agent 当可信主体，要通过任务协议、日志、阻塞、本地 commit、diff 和人工复查来控制 AI 输出。这个定位和 Spec Kit 不冲突。([GitHub][2])

---

# 3. 哪些东西最值得你学

## 第一优先级：学习它的 command 文件格式

Spec Kit 的 command 文件有几个优秀点：

```text
1. 有 description
2. 有 handoffs
3. 可声明 scripts
4. 有严格 outline
5. 有 validation
6. 有 pre/post hooks
7. 有明确 output artifact
```

你应该把 iota 的 prompt 文件升级成类似结构。

例如：

```text
.agent/commands/iota.run-batch.md
.agent/commands/iota.check.md
.agent/commands/iota.import-speckit.md
.agent/commands/iota.review.md
.agent/commands/iota.block.md
```

而不是只放在：

```text
.agent/prompts/
```

因为 “prompt” 听起来像一次性文本；“command” 听起来像可执行协议。

---

## 第二优先级：学习它的 manifest/hash 管理

这是你当前缺口最大的一块。

你现在如果把 `.agent/` 复制进真实项目，后续升级会遇到问题：

```text
哪些文件是模板原样？
哪些文件被用户改过？
哪些文件是 agent 生成的？
哪些文件可以覆盖？
哪些文件必须保留？
```

Spec Kit 用 manifest + hash 解决这个问题。你应该直接学。

---

## 第三优先级：学习它的 integration abstraction

你现在仓库主要面向 Codex，但面试时如果说“这是 agent harness”，面试官可能问：

```text
为什么只适配 Codex？
Claude Code 呢？
Gemini 呢？
Cursor 呢？
```

你不需要支持 30 个 agent，但可以支持 3 档：

```text
codex
claude
generic
```

尤其是 generic 很重要。Spec Kit 的 generic integration 允许用户传 `--commands-dir`，用于未列出的 agent。([GitHub Pages][11])

你的 iota 可以也做：

```bash
iota init --agent codex
iota init --agent claude
iota init --agent generic --commands-dir .myagent/commands
```

---

## 第四优先级：学习它的 artifact chain

Spec Kit 的强处是 artifact 之间有上下游：

```text
constitution.md
↓
spec.md
↓
plan.md + research.md + data-model.md + contracts/ + quickstart.md
↓
tasks.md
↓
implement
↓
analyze
```

你的 iota 现在更像：

```text
goal → tasks → batch → runlog
```

建议升级成：

```text
source spec
↓
iota task
↓
iota batch
↓
runlog / blockers / review
↓
checkpoint commit
↓
human acceptance
```

你不需要自己生成 spec，但你必须追踪 task 来源。

---

## 第五优先级：学习它的 analyze 思路

`/speckit.analyze` 是 read-only cross-artifact analysis。它不改文件，只检查 spec、plan、tasks 之间的重复、歧义、缺失、constitution 冲突、coverage gap、术语漂移、任务覆盖率等。([GitHub][16])

这非常适合你的 iota。

你应该做：

```bash
iota check --pre-run
iota check --post-run
iota review --read-only
```

其中 `iota review --read-only` 专门检查：

```text
任务是否超 Scope
git diff 是否超 allowed paths
是否修改了 Do Not 区域
是否有任务成功但 checks 没跑
是否有 BLOCKERS 被忽略
是否有 RUNLOG 缺失
是否有任务状态不一致
```

这就是你的差异化价值。

---

# 4. 哪些东西不要照搬

## 不要照搬 `/speckit.implement`

Spec Kit 的 `/speckit.implement` 会尝试根据 `tasks.md` 执行所有任务，并按 phase 推进。它有 checklist 检查、ignore 文件创建、task parsing、phase-by-phase execution、mark task done 等规则。([GitHub][17])

但对你的“长时间无人值守安全执行”目标来说，它还是太宽了。

你的 iota 不应该说：

```text
执行所有 tasks.md
```

而应该说：

```text
只执行 active batch 中明确列出的 tasks
只改 allowed paths
遇到不确定立即 block
必须留下 runlog/checks/diff summary
```

这是你比 Spec Kit 更安全的地方。

---

## 不要照搬它的巨大 prompt

Spec Kit 的 command prompt 很长，适合通用工具，但对你的 harness 来说可能 context bloat。你的目标是长期运行、低歧义、可审计，所以 command 要更短、更机械化。

你的 command 应偏向：

```text
读取状态
验证边界
执行一个小批次
记录证据
停止或交接
```

而不是让 agent 在一个 prompt 里做过多推理。

---

## 不要把所有可扩展能力都做成插件生态

Spec Kit 已经有 extension catalog、preset catalog、community ecosystem。你个人项目现在没必要复制这套生态。

你的 v1 只需要：

```text
本地 extension 目录
本地 preset 目录
本地 manifest
本地 check CLI
```

等你有真实 demo 之后再谈 catalog。

---

# 5. 你应该怎么“调用 Spec Kit”

## 路线 A：在真实项目里直接使用 Spec Kit，再导入 iota

这是最简单、最稳的路线。

在项目中：

```powershell
uvx --from git+https://github.com/github/spec-kit.git specify init . --integration codex --integration-options="--skills" --script ps
```

然后用 Spec Kit：

```text
$speckit-constitution
$speckit-specify
$speckit-clarify
$speckit-plan
$speckit-tasks
$speckit-analyze
```

如果是非 Codex slash command 风格，官方 Quick Start 是：

```text
/speckit.constitution
/speckit.specify
/speckit.clarify
/speckit.plan
/speckit.tasks
/speckit.analyze
/speckit.implement
```

([GitHub Pages][4])

然后你不要直接跑 `/speckit.implement`。你写一个：

```bash
iota import-speckit specs/001-feature/tasks.md
```

生成：

```text
.agent/tasks/ready/T001-...
.agent/tasks/ready/T002-...
.agent/batches/ready/batch-001-foundation.md
.agent/batches/ready/batch-002-us1.md
```

这就是最佳组合。

---

## 路线 B：做 Spec Kit extension

你可以把 iota 做成 Spec Kit extension：

```bash
specify extension add iota-governance
```

它新增命令：

```text
/speckit.iota.import
/speckit.iota.batch
/speckit.iota.check
/speckit.iota.review
```

Spec Kit 官方 extension 机制就是为“新增命令、外部工具集成、quality gate”准备的。([GitHub Pages][14])

但这条路线现在不适合你第一步，因为要符合 Spec Kit extension 格式、catalog、安装逻辑，成本更高。

建议第二阶段再做。

---

## 路线 C：做 Spec Kit preset

如果你只想修改 Spec Kit 的模板，例如强制 tasks.md 里带：

```text
Allowed Files
Do Not
Fallback
Review Gate
```

那应该做 preset，不是 extension。官方定义 preset 是覆盖 command/template/script，而不改变 tooling。([GitHub Pages][18])

但是你的 iota 不只是改模板，它还要管执行状态、日志、阻塞、checkpoint。因此 preset 不够。最多可以做一个：

```text
iota-safety-preset
```

让 Spec Kit 生成更适合被 iota 导入的 `tasks.md`。

---

# 6. 我建议你的实际路线

## Phase 1：直接调用 Spec Kit，不改它

你的真实项目工作流先变成：

```text
1. specify init . --integration codex --integration-options="--skills"
2. 用 Spec Kit 生成 specs/001-xxx/spec.md
3. 用 Spec Kit 生成 plan.md / tasks.md
4. 不直接跑 speckit implement
5. 用 iota 导入 tasks.md
6. 用 iota batch 执行
```

这一步的目标是验证：Spec Kit 生成的 tasks.md 是否足够被你的 harness 消费。

---

## Phase 2：做 `iota import-speckit`

这是你最应该写的第一个工具。

输入：

```text
specs/001-feature/tasks.md
specs/001-feature/spec.md
specs/001-feature/plan.md
```

输出：

```text
.agent/tasks/ready/T001-setup.md
.agent/tasks/ready/T002-foundation.md
.agent/tasks/ready/T010-us1-contract-test.md
.agent/batches/ready/batch-001-setup.md
.agent/batches/ready/batch-002-foundation.md
.agent/batches/ready/batch-003-us1.md
```

每个 iota task 自动补：

```markdown
## Source
- Spec: specs/001-feature/spec.md
- Plan: specs/001-feature/plan.md
- Source Task: T012 [US1] ...
- User Story: US1
- Requirement IDs: inferred or TODO

## Scope
## Allowed Files
## Success Criteria
## Checks
## Do Not
## Fallback
```

这会让你项目立刻有“和 Spec Kit 互补”的证据。

---

## Phase 3：做 `iota check`

先不要做 runner。先做 checker。

```bash
iota check --pre-run
iota check --post-run
iota check --speckit specs/001-feature
```

检查：

```text
active batch 是否存在
batch 引用 task 是否存在
task 必填字段是否完整
task 是否引用 spec/plan
Allowed Files 是否存在
git diff 是否越界
RUNLOG 是否更新
BLOCKERS 是否格式正确
done task 是否有 checks
Spec Kit tasks 是否全部导入
```

这一步会把你的项目从“文档模板”变成“可验证控制协议”。

---

## Phase 4：做 Spec Kit extension

等上面跑通后，再包装成：

```text
iota-governance Spec Kit extension
```

新增命令：

```text
/speckit.iota.import
/speckit.iota.plan-batches
/speckit.iota.check
/speckit.iota.review
```

这时面试官如果问“这是不是又一个 Spec Kit”，你的回答会非常稳：

> 不是。我直接复用了 Spec Kit 作为上游 spec/task producer。我做的是下游 execution governance extension，把 Spec Kit 的 tasks 转成 active batch，并用 scope、allowed paths、runlog、blockers、git diff 和 checker 限制 agent 执行。

---

# 7. 对你仓库的具体改进清单

按优先级：

```text
P0
- 修复 README / .agent/*.md 的 Markdown 换行，保证 diff 可读。
- 新增 README: Relationship with Spec Kit。
- 明确写：iota is not a Spec Kit clone; it is execution governance.

P1
- 新增 .agent/SPEC_POLICY.md。
- 修改 task schema，加入 Source / Requirement IDs / User Story / Plan Reference。
- 新增 .agent/commands/，把 prompts 升级成 command protocol。

P2
- 实现 iota-check。
- 实现 iota-import-speckit。
- 增加 .agent/iota.manifest.json。

P3
- 做一个 examples/spec-kit-iota-demo/。
- 展示：Spec Kit spec/plan/tasks → iota tasks/batches → runlog/blockers/review → git diff。

P4
- 再考虑 Spec Kit extension / preset。
```

---

# 8. 面试时怎么说

你可以这样讲：

> 我研究了 GitHub Spec Kit 后，没有选择重写它。Spec Kit 已经很好地解决了 spec-driven development 的上游问题：从需求生成 spec、plan 和 tasks，并且适配多个 AI coding agents。
>
> 但它的执行阶段仍然更像“让 agent 按 tasks.md 实现”。我的 iota-agnt01 关注的是下一层：agent runtime governance。也就是当任务已经生成后，如何限制 agent 只能执行 active batch，如何约束 allowed paths，如何记录 BLOCKERS 和 RUNLOG，如何做 checkpoint commit，如何让人类通过 diff 和 review report 验收。
>
> 所以我的路线不是替代 Spec Kit，而是把 Spec Kit 当 upstream producer，把 iota 做成 downstream execution harness。下一步我会做 `iota import-speckit` 和 `iota check`，把 Spec Kit 的 tasks 转成可审计、可恢复、可中断的 batch 执行协议。

这个表达比“我也做了一个 Spec Kit”强很多。

## 最终建议

你应该**调用 Spec Kit**，同时借鉴它的 4 个工程机制：

```text
1. CLI bootstrap
2. command/frontmatter/script/handoff 协议
3. integration registry + manifest/hash tracking
4. extension/preset 分层
```

但你的核心差异必须保留：

```text
Spec Kit = specification pipeline
iota-agnt01 = execution governance harness
```

不要把 iota 做成另一个 Spec Kit。把它做成 Spec Kit 之后的安全执行层，价值更明确，也更适合你的 agent harness 长期方向。

[1]: https://github.github.com/spec-kit/ "GitHub Spec Kit | Spec Kit Documentation "
[2]: https://github.com/Kagurazaka-Chiaki/iota-agnt01 "GitHub - Kagurazaka-Chiaki/iota-agnt01: Agent more. Agency less. Less agency. More agent. · GitHub"
[3]: https://raw.githubusercontent.com/github/spec-kit/main/pyproject.toml "raw.githubusercontent.com"
[4]: https://github.github.com/spec-kit/quickstart.html "Quick Start Guide | Spec Kit Documentation "
[5]: https://raw.githubusercontent.com/github/spec-kit/main/templates/spec-template.md "raw.githubusercontent.com"
[6]: https://raw.githubusercontent.com/github/spec-kit/main/templates/plan-template.md "raw.githubusercontent.com"
[7]: https://raw.githubusercontent.com/github/spec-kit/main/templates/tasks-template.md "raw.githubusercontent.com"
[8]: https://github.com/github/spec-kit "GitHub - github/spec-kit:  Toolkit to help you get started with Spec-Driven Development · GitHub"
[9]: https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/specify.md "raw.githubusercontent.com"
[10]: https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/plan.md "raw.githubusercontent.com"
[11]: https://github.github.com/spec-kit/reference/integrations.html?utm_source=chatgpt.com "Supported AI Coding Agent Integrations | Spec Kit ..."
[12]: https://github.com/github/spec-kit/blob/main/src/specify_cli/integrations/__init__.py "spec-kit/src/specify_cli/integrations/__init__.py at main · github/spec-kit · GitHub"
[13]: https://github.com/github/spec-kit/blob/main/src/specify_cli/integrations/base.py "spec-kit/src/specify_cli/integrations/base.py at main · github/spec-kit · GitHub"
[14]: https://github.github.com/spec-kit/reference/extensions.html?utm_source=chatgpt.com "Extensions | Spec Kit Documentation"
[15]: https://github.github.com/spec-kit/reference/overview.html "CLI Reference | Spec Kit Documentation "
[16]: https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/analyze.md "raw.githubusercontent.com"
[17]: https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/implement.md "raw.githubusercontent.com"
[18]: https://github.github.com/spec-kit/reference/overview.html?utm_source=chatgpt.com "CLI Reference | Spec Kit Documentation"
