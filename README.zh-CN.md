# AI-first Vibe Coding Skill

![BOOMKALAKASHA 水印](assets/brand/watermark-auto.svg)

[English](README.md) · [快速开始](docs/quick-start.zh-CN.md) · [AI 操作指南](docs/ai-operation-guide.zh-CN.md) · [品牌](docs/brand.md) · [变更日志](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md) · [支持](SUPPORT.md) · [安全策略](SECURITY.md)

> **让 AI 自主分工，把交付交给证据验收。**
>
> **Let AI divide the work; let evidence earn the release.**

在明确授权边界内，这个 Skill 会让 Codex 或其他编码 Agent 自主拆解目标、按需分工、完成实现与独立复核，再通过多轮迭代让证据决定是否交付。它适合服务重构、跨仓协作、长周期交付和多轮验收复盘，而不只是生成代码。

Vibe Coding 覆盖 Web、后端服务、CLI、桌面应用、自动化和数据任务。新建结果路径时使用[第一价值指南](references/vibe-coding.md)与[任务契约](templates/vibe-task-contract.md)，按实际入口选择证据；局部修复保持与风险相称的流程。

架构与harness演进使用[架构优化方法](references/architecture-optimization.md)：同一事实一处维护，以引用导航，可信复用上下文，从黄金路径推进到整个批准范围的集成验收。工程harness拥有可观测的工作环境和检查入口，具体业务行为仍由项目拥有。

<!-- icarus-release-fact: dynamic -->
公开 GitHub Releases 状态与下载物料请查看
[最新 GitHub Release](https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/latest)
和[完整发布记录](https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases)。
可复现安装应使用不可变标签物料；仅创建标签不能证明 Release 门禁已经通过。

## 一眼看懂：它能帮你做什么

| 你想完成的事 | 这个 Skill 怎么帮你 | 最后拿到什么 |
| --- | --- | --- |
| 完成一个安全的本地小改动 | 先使用三字段 Lite 卡片，只有风险或范围扩大才升级流程 | 目标、精确允许写集和聚焦验证，不用为小事堆流程 |
| 把模糊目标变成可执行计划 | 先梳理结果、边界、契约、Case 和决策点，再进入编码 | 任务基线、Spec 和可追踪验收 Case |
| 优化架构与Agent工作环境 | 复用契约所有者和地图，按路径选宿主指南，验证逐入口启用 | 可达上下文、持久任务记录和全范围集成证据 |
| 把长任务交给多个 Agent | 为每个 Agent 划定写集、角色和停止条件，并按实时容量信号调整并发 | 一份统一执行台账，而不是散落的“已完成”消息 |
| 判断改动是否真的可以放行 | 分开源码、构建、运行、业务、发布和切流证据 | 带 `P0/P1` 门禁、明确未知项的放行结论 |
| 在 GitHub、GitLab 或 Jenkins 上安全交付 | 按仓库选择交付 profile，把提交、评审、标签和部署证据分开 | 可审查、可回滚、证据边界清晰的分支/MR/PR 路径 |
| 让长任务交接容易读懂 | 先给结论和 3–5 条关键结果，再给证据与限制，最后列出实际使用的 Skill/插件 | 不用重放工具流水也能复核的决定 |
| 把重复反馈沉淀成长期引导 | 将可复用经验按用户习惯、项目规范、组织策略、公共方法或本地层级分类沉淀，并在进化后验证 | 带所有者、证据和下一次复核的 `collabEvolutionSummary` |

它尤其适合服务重构、跨仓改动、面向生产的数据链路，以及“测试通过”仍不足以回答是否可用的长周期任务。

## 60 秒路径

1. 让 Agent 宿主读取本仓库的 `SKILL.md`，或按[安装、升级、回滚与卸载指南](docs/quick-start.zh-CN.md)安装；[AI 操作指南](docs/ai-operation-guide.zh-CN.md)给出最小安全工作闭环。
2. 如果只是一个安全的本地改动，先使用 [Lite 任务卡](templates/lite-task-card.md)：目标、允许影响和验证。任务更大时，再建立基线、用户路径、验收 Case 和最小安全写集。
3. 非简单任务复用持久记录，缺失内容再参考[执行台账](templates/execution-ledger.md)和[任务基线](templates/task-baseline.md)补齐。压缩、来源变化或目标切换后重新定位受影响事实；派发时核对容量。
4. 按下面的本地校验命令回收证据。除非在对应宿主中真实观察到行为，宿主发现或运行态仍是 `DOCUMENTED_ONLY`。

如果只是单行翻译、简单问答或纯信息查询，不必套用完整流程。若是可聚焦验证的本地代码/文档修复，优先使用 [Lite 交付](references/lite-delivery.md)，而不是完整台账。

共享文档和 Git 归属按[文档与 Git 边界](references/document-git-boundary.md)判断；可复用协作经验、工作流改进、用户反馈与 Skill 进化按[AI 协作沉淀与进化闭环](references/skill-promotion-and-feedback.md)处理。项目事实和私有偏好仍由各自所有者维护。

### 用真实记录判断 Skill 是否有帮助

不要把下载量或打包流程的完整度当成用户价值。若要对比“不使用 Skill、只给短提示词、使用 AI-first”，复制
[`comparative-trials.template.json`](evals/comparative-trials.template.json)，让三组执行同一个任务和同一套成功标准，再校验记录：

```powershell
python scripts/check_comparative_trials.py --results path/to/results.json
```

模板故意标记为 `PLANNED`。只有人或真实宿主记录观察到的状态、耗时、返工次数以及三组一致的验收标准后，它才成为证据；它不能证明外部采用，也不能代替有统计意义的用户研究。

## 你会得到什么

**示意结果——以下仅展示交付格式，不代表你的仓库已经获得运行或发布证据：**

| 台账字段 | 示例结果 |
| --- | --- |
| 目标 | 拆分一个服务，同时保持既有 API 行为 |
| 工作包 | 契约、实现、独立复核、运行检查 |
| 证据 | 42 个测试通过；运行实例身份仍为 `NOT_RUN` |
| 门禁 | `P0：0 个未关闭`；`P1：0 个未关闭`；候选状态为 `STATIC_PASS_PENDING_RUNTIME` |

真正的产物不只是代码，而是一条可复核的决策链：改了什么、观察到了什么、
还有什么未知，以及为什么当前可以或不可以放行。

## 核心亮点

- 按风险从单文件修复平滑扩展到跨仓库、跨运行态交付，小任务不堆文档，大任务不省验收。
- 明确区分源码、构建、测试、运行、业务、发布、部署与切流证据。
- 核对规范与当前事实，可信复用上下文；目标有实质歧义时等待必要答复，同时推进独立工作。
- 模块资料与模块AGENTS分别判断：以唯一规格、决定、代码符号和Case组成引用式地图，宿主入口保持薄且按路径选用。
- 黄金路径贯通后逐入口启用，再集成验收整个批准范围；单切片不代表P0加P1任务完成。
- 保护脏工作区；建分支、提交、推送、PR、标签、发布、部署、写库、重启和清理分别管理。
- 用“需求 → 契约 → Case → 实现 → 证据 → 放行状态”避免上下文漂移。
- 支持 Controller / Implementer / Reviewer 多 Agent 协作，但不把子 Agent 的完成声明直接当作验收。
- 支持可选的 GitHub 开源迭代发版模式，同时兼容项目自行定义的 GitLab/Jenkins/客户分支规则。
- 不绑定特定模型或 IDE；没有运行证据就主动降级结论。

## 配套项目

- [Icarus Harness Java Scaffold](https://github.com/boomkalakasha/Icarus-harness-java-scaffold)：面向工程harness的Java脚手架；可执行能力与验证状态由该仓库拥有。
- [Icarus 开源治理](https://github.com/boomkalakasha/icarus-open-source-governance-skill)：准备开源时扫描来源与隐私风险，整理双语文档和发布证据。

## 安装

### Codex

```powershell
git clone --depth 1 https://github.com/boomkalakasha/ai-first-vibe-coding-skill.git "$env:USERPROFILE\.codex\skills\ai-first-vibe-coding"
```

这是最短的可用安装路径。重载 Codex 会话后，可显式使用
`$ai-first-vibe-coding`，也可通过匹配的研发任务描述触发。其他宿主请让
其读取 `SKILL.md`，并以 [AI 操作指南](docs/ai-operation-guide.zh-CN.md)
作为不绑定具体厂商的基础工作约定。

对于 1.4.1 打包候选，执行 `pwsh -NoProfile -File scripts/package.ps1 -Version 1.4.1`，检查 `dist/manifest.json` 和 `dist/SHA256SUMS.txt`，再遵循宿主的安装文档。生成归档不等于 Codex 或其他宿主已经安装它，也不代表 1.4.1 已公开发布。

### 其他 Agent

让宿主读取仓库根目录的 `SKILL.md`。不同宿主对目录、frontmatter 和工具映射的支持不同，请先参考[兼容性矩阵](compatibility.md)并自行运行验证，不要把“可读取 Markdown”误写成“全部能力已验证”。

## 适用示例

- “重构这个服务，保留既有行为，并证明受影响的数据链路仍然可用。”
- “复盘这个功能分支能否 1:1 替换当前服务，源码、运行态和切流分别给证据。”
- “多 Agent 分模块实现，再由独立 Reviewer 和主 Agent 验收，直到 P0/P1 清零。”
- “把内部脚手架安全适配后开源到 GitHub，不要泄露 GitLab/Jenkins/客户信息。”

## 本地验证

```powershell
python scripts/validate.py
python scripts/run_evals.py
pwsh -NoProfile -File scripts/package.ps1 -Version 1.4.1
```

验证器检查 Skill frontmatter、JSON、相对 Markdown 链接、BOM、已知内部信息模式和必要文件。它不能代替人工版权审查、完整历史 secret 扫描或真实运行态验收。

打包器只暂存一次源树，再生成 `.zip`、`.skill`、`manifest.json` 和 `SHA256SUMS.txt`。在 Git checkout 中，manifest 会标记源树为 `clean` 或 `dirty`；从已安装快照运行非发版打包时，会记录 `sourceCommit=UNAVAILABLE`、`sourceTree=unavailable`。只有干净的确切 tag 包才能进入发版审查，发版打包必须在 Git worktree 中执行。

## 仓库结构

```text
SKILL.md                    核心路由与执行协议
references/                 详细工作流和交付 profile
templates/                  可复制的基线、台账与追踪模板
evals/                      行为与触发场景
scripts/validate.py         无第三方依赖的结构校验
scripts/package.ps1         带 SHA-256 的可重复执行打包
.github/                    公开协作、CI、安全与发版自动化
```

## Git 发版模式

公共核心不携带内部制度，采用以下分层：

`公开核心 → 组织策略 → 项目规范 → 本机偏好`

这表示内容归属，不表示覆盖顺序；当前授权和项目规范优先于组织、本机与公开默认值。
已公开旧历史的迁移边界见[历史说明](references/legacy-public-history.md)。

- `project-defined`：以项目最近作用域内的规则为准。
- `github-open-source`：受保护 `main`、PR、SemVer tag、GitHub Release、校验和、可选来源证明和 fork 安全 CI。
- `organization-supplied`：使用项目明确选择的私有组织策略；分支、CI 和客户交付细节不进入这个公共包。

GitHub Release 代表公开源码/物料发布，不等于生产部署，也不等于客户现场验收。

需要完整公开仓库就绪流程时，可在宿主实际提供时转交给可选的 `icarus-open-source-governance` companion。这里的名称只是路由提示，不代表宿主已安装；GitHub Release 也不等于仓库设置或生产部署已经核验。

## 可选品牌示例

可选的 BOOMKALAKASHA 水印和头像副本只是本地文档资产。可选的 BOOMKALAKASHA 使用不代表项目归属、支持承诺，也不授权修改个人 GitHub profile；详见[品牌说明](docs/brand.md)。

## 状态与限制

自动化检查只验证结构和确定性断言，不能证明所有 Agent 宿主都会完全一致地执行指令。当前兼容性证据见[兼容性矩阵](compatibility.md)，公开 eval 的边界见 [evals](evals/README.md)。

## 开源边界

本仓库只包含通用化方法与示例，不应提交公司制度原文、内网地址、客户标识、凭据、真实业务数据或专有复盘材料。贡献者必须确认有权按 Apache-2.0 提交对应内容。

## 许可证

Apache License 2.0。贡献者需确认拥有相应内容的公开授权，且提交不包含公司、客户或个人敏感信息。
