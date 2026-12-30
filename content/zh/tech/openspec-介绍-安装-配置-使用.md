---
title: "OpenSpec-介绍-安装-配置-使用"
description: ""
date: 2026-12-30T01:10:00+08:00
image: ""
math: false
license:
comments: true
draft: false
build:
    list: always
tags : [AGI, OpenSpec]
categories: 技术
lastmod: 2026-12-30T01:10:00+08:00
---
# OpenSpec 介绍、安装、配置与使用指南
> **OpenSpec** —— 一个轻量级的规范驱动开发（Spec-Driven Development, SDD）框架，为 AI 编码助手而设计。

官网：<https://openspec.dev/> ｜ GitHub：<https://github.com/Fission-AI/OpenSpec> ｜ License: MIT

## 一、OpenSpec 是什么？
OpenSpec 是由 Fission 团队开源的**规范驱动开发框架**，核心理念是：**"先就需求达成一致，再自信地编写代码"（Agree first, then build confidently）**。

当需求只存在于聊天记录里时，AI 编码助手虽然强大，但行为往往不可预测。OpenSpec 在代码之上加了一层轻量的"规范层"，让你和 AI 在动手写代码之前，先就"要构建什么"达成共识。

### 设计哲学
```
→ 流畅而非僵化（fluid not rigid）
→ 迭代而非瀑布（iterative not waterfall）
→ 简单而非复杂（easy not complex）
→ 面向棕地（brownfield）而非仅限绿地项目
→ 从个人项目到企业都可扩展
```
### 核心特性
1. **审查意图，而不仅仅是代码**

   每次 OpenSpec 变更都会产生一个 **spec delta（规范增量）**，捕捉系统需求的变化。评审者无需深挖代码，即可快速理解"这次改动到底改了什么需求"。

1. **持久化的上下文**

   规范文件存放在代码仓库里，按能力（capability）组织。当 AI 需要了解一个功能应该如何运作时就读取规范；新成员加入时浏览规范库即可理解系统。上下文不会因为会话结束或人员离开而消失。

1. **几秒内可评审**

   你描述想要做的改动后，OpenSpec 会生成评审所需的一切：提案文档、拆解后的实现任务、技术设计决策，以及展示需求变化的 spec deltas。在写任何代码之前，你先评审并完善计划，尽早发现偏差。

### 与同类工具对比
|对比对象|特点|OpenSpec 的差异|
|---|---|---|
|**GitHub Spec Kit**|彻底但 heavyweight，僵化的阶段门、大量 Markdown、Python 环境|更轻量，可自由迭代|
|**AWS Kiro**|强大但锁定在其 IDE 和 Claude 模型|OpenSpec 与你已有的工具配合工作|
|**不使用任何工具**|模糊的提示词，不可预测的结果|用最小的仪式感带来可预测性|

### 支持的 AI 编码工具（30+）
原生集成（内置自定义斜杠命令）的工具包括：Claude Code、Cursor、Codex、GitHub Copilot、OpenCode、Windsurf、Gemini CLI、Antigravity、Cline、RooCode、Kilo Code、Amazon Q、Qoder、Auggie CLI、Qwen Code、CodeBuddy、CoStrict、Crush、Factory Droid、iFlow 等。

## 二、安装
### 前置要求
OpenSpec 是一个 Node.js CLI，**需要 Node.js 20.19.0 或更高版本**。

```bash
node --version
```
若输出 `v20.19.0` 或更高即可；否则请从 [nodejs.org](https://nodejs.org/) 安装新版本，或通过版本管理器（nvm、fnm、asdf、volta）安装。

> 工作流本身运行在 AI 编码工具中（Claude Code、Cursor 等支持列表中的任意工具），CLI 只是用于项目初始化和管理。

### 标准安装（npm 全局安装）
```bash
npm install -g @fission-ai/openspec@latest
```
### 其他包管理器
**Yarn**：仅 Yarn Classic (1.x) 支持 `yarn global add`，现代 Yarn 已移除全局安装，请改用 npm/pnpm/bun。

**Bun**：可以安装但不能运行 CLI，仍需机器上有 Node（否则会报 `env: node: No such file or directory`）。

**Deno**（需显式权限标志）：

```bash
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@latest
```
> 若 Deno 无法解析 `@latest`，可固定版本范围：`npm:@fission-ai/openspec@^1.7.0`。

**Nix**（仓库内置 flake）：

```bash
nix profile install github:Fission-AI/OpenSpec
# 或一次性运行而不安装：
nix run github:Fission-AI/OpenSpec -- --version
```
### 让你的 AI 助手代为安装
在 AI 聊天中粘贴：

```
Fetch https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md and follow it.
```
或在终端把它管道给 CLI 代理（以 Claude Code 为例）：

```bash
curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md | claude
```
### 验证安装
```bash
openspec --version
```
打印出版本号即说明 CLI 已在 PATH 中。CLI **每台机器只需安装一次**。

### 更新
```bash
# 升级 CLI 包
npm install -g @fission-ai/openspec@latest

# 在每个使用过 init 的项目内刷新生成的 skills 和 commands
openspec update
```
> 在 Deno 上需重新运行 Deno 安装命令并加 `-f`；在 Nix 上使用 `nix profile upgrade openspec`。

全局 npm 安装绑定到具体的 Node 安装。用 nvm 切换 Node 版本后 `openspec` 命令不会跟随，需在新版本下重新安装。

### 卸载
```bash
# 1. 移除 shell 补全（如果配置过）
openspec completion uninstall

# 2. 移除包
npm uninstall -g @fission-ai/openspec
# Deno: deno uninstall --global openspec
# Nix:  nix profile remove openspec

# 3. 删除残留（可选）
#    - 生成的 agent 文件：各项目下 .claude/ 或 .agents/ 中的 openspec-* skills 和 opsx 命令
#    - 旧版本残留：CLAUDE.md / AGENTS.md 中的标记块、~/.codex/prompts 下的 opsx-*.md
#    - openspec/ 文件夹：specs/ 和 changes/archive/ 是纯 Markdown，脱离 OpenSpec 也可阅读
#    - 每机器状态：~/.config/openspec/（设置与遥测 id）、~/.local/share/openspec/（schema 覆盖与 store 注册）
#      Windows: %APPDATA%\openspec、%LOCALAPPDATA%\openspec
```
卸载过程**不会触碰你的源代码**。

## 三、配置
### 项目初始化
在项目根目录运行：

```bash
cd <your-project>
openspec init
```
`init` 会询问你使用哪些 AI 工具，为所选工具写入工作流文件，并报告结果：

```
OpenSpec Setup Complete

Created: Claude Code
6 skills and 6 commands in .claude/
Config: openspec/config.yaml (schema: spec-driven)
```
完成后**重启 IDE** 让新命令生效。

`init` 创建两类内容：

1. **`openspec/` 文件夹**（仓库根目录）—— 所有 OpenSpec 制品存放处：

   ```    openspec/    ├── config.yaml     项目设置与给 AI 的上下文    ├── specs/          你的规范（初始为空）    └── changes/        进行中的变更（初始为空）        └── archive/    完成的变更归档至此    ```

1. **工作流文件**（skills 和 commands）—— 安装到 AI 工具的目录（`.agents/`、`.claude/` 等）。默认安装的工作流：

   ```    .agents/skills/    ├── openspec-explore/              先思考一个想法    ├── openspec-propose/              提出变更    ├── openspec-apply-change/         实现变更的任务    ├── openspec-update-change/        修订变更计划    ├── openspec-sync-specs/           把变更的 spec 更新同步到 specs/    ├── openspec-archive-change/       把完成的变更移到归档    ├── openspec-verify-change/        校验实现是否匹配计划（默认不包含）    └── openspec-bulk-archive-change/  批量归档（默认不包含）    ```

   每个工作流默认以两种形式安装：

-   • **Skill**（如 `openspec-apply-change`）：你提出需求时 agent 自动拾取的指令。
-   • **Command**（如 Claude Code 中的 `/opsx:apply`）：同一工作流的键入入口，名字更短。

   两者功能完全等价。部分工具仅以 skill 形式安装。

> `init` 是安全的，可重复运行：已设置的工具会显示 `Refreshed` 而非 `Created`；勾选新工具则会追加。可用 `--tools` 标志跳过选择器。

### 项目配置文件 `openspec/config.yaml`
`config.yaml` 承载项目设置与给 AI 的上下文，初始化时默认使用 `spec-driven` schema。它告诉 AI 当前项目的工作方式、命名约定、技术栈等。可通过 [Project config 文档](https://openspec.dev/docs/project-config) 了解可调字段。

### Profile（工作流集合与交付形式）
通过交互式选择器调整交付形式与工作流集合：

```bash
openspec config profile
```
例如切换为"仅 skills"：

```
Current profile settings
  Delivery: both

? What do you want to configure? Delivery only
? Delivery mode (how workflows are installed): Skills only

Config changes:
  delivery: both -> skills
? Apply changes to this project now? (Y/n) y
```
回答 yes 会立即应用到当前项目，其他项目在下次 `openspec update` 时生效。该设置为**每机器全局**。

默认 profile 包含 `/opsx:explore` 和 `/opsx:propose`。若需扩展工作流（`/opsx:new`、`/opsx:continue`、`/opsx:ff`、`/opsx:verify`、`/opsx:bulk-archive`、`/opsx:onboard`），通过 `openspec config profile` 选择并在项目中 `openspec update`。

### 遥测配置
OpenSpec 收集匿名使用统计（仅命令名与版本，无参数、路径、内容或 PII，CI 中自动禁用）。任一方式即可关闭：

```bash
# 全局配置
openspec config set telemetry.enabled false

# 或通过环境变量覆盖
export OPENSPEC_TELEMETRY=0
# 或
export DO_NOT_TRACK=1
```
## 四、使用
### 基本工作流
OpenSpec 的典型使用流程是 **explore → propose → apply → archive**。在 AI 编码工具中通过斜杠命令驱动。

> 命令名以 `/opsx:propose` 为规范形式，不同工具拼写略有差异：Cursor/GitHub Copilot 为 `/opsx-propose`、Amazon Q 为 `@opsx-propose`、Codex 为 `$openspec-propose`。`openspec init` 会打印你所选工具的正确形式。

### 1. 探索想法：`/opsx:explore`
尚未确定要构建什么时，先用 explore —— 一个零成本的"思考伙伴"，读取你的代码、权衡选项、在动手前成型一个计划。

```
You: /opsx:explore
AI:  What would you like to explore?
You: I want dark mode but I'm not sure how to do it cleanly.
AI:  Let me look at your styling setup...
     Cleanest path here: CSS variables + a small theme context,
     with system-preference detection. No new dependencies. Scope it?
You: Yes, let's do it.
```
### 2. 提出变更：`/opsx:propose <what-you-want-to-build>`
已经知道想要什么时，直接提出。OpenSpec 会创建变更文件夹，生成提案、设计、任务清单与 spec deltas：

```
You: /opsx:propose add-dark-mode
AI:  Created openspec/changes/add-dark-mode/
     ✓ proposal.md — 为什么做、改了什么
     ✓ specs/       — 需求与场景
     ✓ design.md    — 技术方案
     ✓ tasks.md     — 实现清单
     Ready for implementation!
```
变更文件夹结构：

```
openspec/changes/<change-id>/
├── proposal.md   描述这次变更
├── design.md     技术决策
├── tasks.md      实现任务
└── specs/        spec deltas（需求增量）
    └── <capability>/
        └── spec.md
```
**在写任何代码之前，你评审并完善这个计划**，从而尽早发现偏差。

### 3. 实现变更：`/opsx:apply`
按 `tasks.md` 逐项实现：

```
You: /opsx:apply
AI:  Implementing tasks...
     ✓ 1.1 Add theme context provider
     ✓ 1.2 Create toggle component
     ✓ 2.1 Add CSS variables
     ✓ 2.2 Wire up localStorage
     All tasks complete!
```
### 4. 归档变更：`/opsx:archive`
完成后归档，spec 同步更新：

```
You: /opsx:archive
AI:  Archived to openspec/changes/archive/2025-01-23-add-dark-mode/
     Specs updated. Ready for the next feature.
```
### 规范长什么样？
纯 Markdown —— 带具体场景的需求，无需学习特殊语法。例如 `openspec/specs/auth-session/spec.md`：

```
# auth-session Specification

## Purpose
Manage user session lifecycle including creation, validation, and expiration.

## Requirements

### Requirement: Session expiration
The system SHALL expire sessions after a configured duration.

#### Scenario: Default session timeout
- GIVEN a user has authenticated
- WHEN 24 hours pass without activity
- THEN invalidate the session token
- AND require re-authentication
```
spec delta 则以 diff 形式呈现需求变化，便于评审：

```
### Requirement: Session expiration
- The system SHALL expire sessions after a configured duration.
+ The system SHALL support configurable session expiration periods.

#### Scenario: Default session timeout
- - WHEN 24 hours pass without activity
+ - WHEN 24 hours pass without "Remember me"
```
### CLI 命令速查
CLI 命令用于项目设置、校验、状态检查与管理，是 AI 斜杠命令的补充。

|类别|命令|用途|
|---|---|---|
|**Setup**|`init`, `update`|初始化与更新项目|
|**Stores**|`store setup/register/unregister/remove/list/doctor`|管理独立规划仓库（beta）|
|**Health**|`doctor`|报告根的关系健康度|
|**Working context**|`context`|组装工作集（root + 引用的 stores）|
|**Worksets**|`workset create/list/open/remove`|个人本地工作视图|
|**Browsing**|`list`, `view`, `show`|浏览变更与规范|
|**Validation**|`validate`|校验变更与规范|
|**Lifecycle**|`archive`|归档完成的变更|
|**Workflow**|`new change`, `status`, `instructions`, `templates`, `schemas`|制品驱动工作流支持|
|**Schemas**|`schema init/fork/validate/which`|创建与管理自定义工作流|
|**Config**|`config`|查看与修改设置|
|**Utility**|`feedback`, `completion`|反馈与 shell 集成|

常用命令示例：

```bash
openspec init                    # 初始化项目
openspec update                  # 刷新生成的 skills/commands
openspec list                    # 列出变更与规范
openspec validate                # 校验
openspec archive <change-id>     # 归档变更
openspec doctor                  # 健康检查
openspec config profile          # 配置工作流 profile
openspec config set telemetry.enabled false   # 关闭遥测
```
### Stores（多仓库规划，beta）
当特性跨 API 服务、Web 应用、共享库等多个仓库时，可使用 **Store** —— 一个独立的规划仓库，沿用同样的 `openspec/` 结构，通过 `git push` 在全团队与所有编码 agent 间共享。

- **跨仓库特性**：一次变更、一份计划，即便代码落在三个仓库。
- **共享需求**：平台团队拥有 spec，产品团队只读引用。
- **先规划后写码**：在 store 中捕获计划，代码仓库稍后跟上。

详见 [Stores User Guide](https://github.com/Fission-AI/OpenSpec/blob/main/docs/stores-beta/user-guide.md)。

### 使用建议
- **模型选择**：OpenSpec 在高推理能力模型上效果最好，官方推荐用于规划与实现。
- **上下文卫生**：OpenSpec 受益于干净的上下文窗口。开始实现前清空上下文，并在会话中保持良好的上下文卫生。
- **提交到 git**：`openspec/` 与工作流文件应像源代码一样提交。团队通过 git（PR、review）协作；`specs/` 与 `changes/archive/` 是系统的活文档。

## 五、类似工具对比与选型建议
规范驱动开发（SDD）赛道近年快速兴起，OpenSpec 并非唯一选择。下面把它与最常被拿来比较的几个工具做横向对比，并给出选型建议。

### 5.1 主流工具横向对比
|维度|**OpenSpec**|**GitHub Spec Kit**|**AWS Kiro**|**不使用任何 SDD 工具**|
|---|---|---|---|---|
|**出品方 / License**|Fission · MIT|GitHub · MIT|AWS · 专有 IDE|—|
|**形态**|CLI + 通用 AI 工具插件|Python CLI（`specify`）+ 通用 AI 工具插件|独立 IDE（也提供 CLI/Web/Mobile）|仅靠聊天记录|
|**运行时依赖**|Node.js 20.19+|Python 3.11+、uv/pipx、Git|Kiro IDE 本体|无|
|**AI 工具耦合度**|工具无关，30+ agent 通用|工具无关，30+ agent 通用|**锁定 Kiro IDE**，模型选择受限|—|
|**核心理念**|流畅、迭代、轻量、棕地优先|结构化、可扩展、企业级、规范"可执行"|规范三阶段（需求→设计→任务）+ 并行任务执行|模糊提示词、一次性生成|
|**工作流**|explore → propose → apply → archive|constitution → specify → plan → tasks → implement → converge|Requirements/Design/Tasks 三阶段，任务按依赖图分 Wave 并行|无固定流程|
|**规范产物**|proposal / design / tasks / **spec deltas**|constitution / spec / plan / tasks（更重的 Markdown）|requirements.md / design.md / tasks.md|无持久化产物|
|**规范存放在哪**|代码仓库内（`openspec/`）|代码仓库内（`.specify/`）|Kiro 管理|无|
|**评审侧重**|**评审意图（spec delta）**，秒级评审|评审完整规范/计划/任务，较重|阶段门评审|靠人脑与 PR|
|**棕地（现有代码库）支持**|**棕地优先**，按需创建 spec|支持但偏绿地，有 Evolving Specs 指南|支持|—|
|**多仓库 / 团队规划**|**Stores（beta）**：独立规划仓库，跨仓库共享 spec|Bundles（角色化套件）、Extensions/Presets 可定制|依托 AWS 生态|难|
|**可扩展性**|schema 自定义、community schemas|**极强**：Extensions + Presets + Bundles 三层定制|受限于 IDE|—|
|**并行执行**|agent 顺序执行 tasks|agent 顺序执行|**任务依赖图分 Wave 并发**，显著缩短执行时间|—|
|**校验/收敛机制**|`validate`、可选 `verify-change`|`/speckit.converge` 对照 spec 追加剩余工作、`analyze` 一致性分析|Correctness（基于属性的测试）|无|
|**上手成本**|低（npm 一条命令 + init）|中（Python 环境 + 多阶段流程）|中（安装 IDE + 学习三阶段）|最低但最不可控|
|**适合规模**|个人 → 企业|团队 → 企业|团队（AWS 生态内）|个人小脚本|

> 注：Spec Kit 已于 2026-08 发布 1.0.0，强调"可适应性"而非稳定性；Kiro 的规范能力在 IDE/CLI/Web 三端可用，Mobile 暂不支持。

### 5.2 各工具的鲜明个性
- **OpenSpec** —— "轻量 + 棕地 + 工具无关"。最小仪式感，spec delta 让评审聚焦于"需求变了什么"而非整篇文档；spec 随代码版本化，跨会话/跨人员持久化；30+ AI 工具通用，不锁定模型与 IDE。
- **GitHub Spec Kit** —— "结构化 + 可扩展 + 企业级"。流程更重更彻底，有 constitution（项目原则）、converge（收敛校验）、analyze（跨制品一致性分析）等阶段；通过 Extensions/Presets/Bundles 三层体系可深度定制，适合有合规/标准化诉求的组织。代价是 Python 环境与较多 Markdown 仪式。
- **AWS Kiro** —— "IDE 内置 + 并行执行"。规范三阶段成熟，`tasks.md` 的依赖图分 Wave 并发执行是独特优势；但绑定 Kiro IDE 与有限模型，灵活性最低。
- **不使用任何工具** —— 需求只活在聊天里，AI 行为不可预测，无法跨会话复用、无法团队协作。适合一次性小脚本，不适合任何需要回顾"为什么这么写"的场景。

### 5.3 选型建议
按场景对号入座：

**选 OpenSpec，如果你：**

- 想要**最低上手成本**的 SDD（一条 npm 命令即可）
- 在**现有代码库（棕地）**上工作，希望按需逐步补 spec 而非一次性生成
- 使用**多种 AI 编码工具**（Claude Code、Cursor、Copilot…），不想被锁定
- 看重**秒级评审**和"需求增量"视角
- 个人开发者或中小团队，需要轻量但持久的规划层

**选 GitHub Spec Kit，如果你：**

- 团队/组织有**合规、标准化、可追溯**诉求（如需强制安全评审门、测试先行、领域术语统一）
- 需要**深度定制工作流**（Extensions 加新能力、Presets 改模板、Bundles 按角色一键配置）
- 接受 Python 环境与较重的多阶段流程，换取更彻底的结构化
- 偏好"可执行规范"理念，重视 converge 收敛与跨制品一致性分析

**选 AWS Kiro，如果你：**

- 已在 **AWS 生态**内，且接受使用 Kiro IDE
- 最看重**任务并行执行**带来的实现速度（依赖图分 Wave）
- 需要规范能力在 **IDE / CLI / Web 多端**一致可用
- 不介意模型与 IDE 的锁定

**选不使用任何工具，如果你：**

- 只是写一次性脚本或原型，不需要回顾设计意图
- 项目极小、单人、短期

### 5.4 一句话决策
> **要轻、要快、要不锁工具 → OpenSpec；要重、要定制、要合规 → Spec Kit；要在 AWS 里并要并行执行 → Kiro。**

如果你的团队还在观望，OpenSpec 是试错成本最低的起点——它的 spec 是纯 Markdown，即使将来切换到其他工具或干脆放弃，这些文档依然可读、依然有价值，不会把你绑死。

## 六、参考链接
- 官网：<https://openspec.dev/>
- GitHub：<https://github.com/Fission-AI/OpenSpec>
- 文档首页：<https://github.com/Fission-AI/OpenSpec/blob/main/docs/README.md>
- Getting Started：<https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md>
- CLI 参考：<https://github.com/Fission-AI/OpenSpec/blob/main/docs/cli.md>
- 命令参考：<https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md>
- Discord 社区：<https://discord.gg/YctCnvvshC>

*本文基于 OpenSpec 官方文档（截至 2026-08）整理。*


