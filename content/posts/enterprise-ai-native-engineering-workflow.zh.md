+++
date = '2026-12-25T22:00:00+08:00'
draft = false
title = '一套能直接用的 AI Coding 工作流：从 Matt Pocock 6 步主链到多微服务团队落地'
description = '不是模型不够聪明，而是大模型的 4 个天生特性让“一句话裸调”在复杂业务下极易翻车。本文完整拆解 Matt Pocock 6 步工程工作流（The Main Flow）及我们在多微服务交易团队的本地化增强：知识库外挂、Jira 适配、Git Worktree 物理隔离、git-guard 机械护栏与真实环境 E2E 证据包闭环。'
tags = ["AI Coding", "Agent Harness", "研发效能", "微服务架构", "工程实践"]
+++

现在几乎每个研发团队都在用 AI 写代码，但各自的用法五花八门。有没有一套相对标准、轻量、经过实战检验的工程工作流，能作为通用底座直接跑起来？

本文基于业界认可度极高的 **Matt Pocock / Claude Code 工程工作流（The Main Flow）**，结合我们在多微服务交易系统团队的真实落地与适配过程，完整拆解这套 7 步 AI Coding 闭环——重点不仅讲原版怎么做，更讲**搬进真实多微服务团队时踩到的缺口，以及我们补齐本地化缺口的工程思路**。

这套流程整体轻量、上手门槛不高：你可以直接找一个日常需求试着跑起来，也可以把它当作通用底座，按需适配到自己的项目环境里。

---

## 一、为什么直接调 AI 容易写出垃圾代码？

![为什么裸调 AI 容易写出垃圾代码](/images/posts/enterprise-ai-native-engineering-workflow/01-llm-4-traits.svg)

大模型的 4 个天生底层特性，决定了在复杂业务场景下不能“一句话裸调”：

1. **遇模糊爱盲猜**：凡是没交代清楚的灰色地带，AI 不会停下来问你，而是擅自替你拍板——最常见于两类模糊地带：
   - **业务需求边界不清**（例如：「把权益/积分兑换成金额」——币种怎么转？精度怎么取？余额不够怎么兜底？AI 盲猜完编译全绿，上线算错钱）；
   - **技术架构方案不清**（例如：「加一个订单数据导出」——没交代走异步 + 从库 + 分页流式、查询语句如何利用现有索引，AI 直接全量查数据库塞进内存，本地 100 条飞快、测试全绿，一上线 10 万条直接 OOM 服务挂掉）。
2. **后训练天生爱迎合（爱拍“彩虹屁”）**：大模型的后训练机制让 AI 习惯顺着人类想法夸、照着写；哪怕你提的方案有明显漏洞，它默认也不会主动反对。你方向对，它能提高效率；你方向错了，它能把错误放大 100 倍。
3. **本质无状态（Stateless）+ 上下文有「聪明区（Smart Zone）」上限**：关掉窗口就全忘（像聪明但健忘的实习生）；而在同一个窗口聊太长，滑出 Smart Zone 又会健忘、串味、顾头不顾尾。
4. **概率相似度输出，极擅长复制历史技术债**：如果仓库里存在历史非规范写法，又没有足够的规范围栏与审查，AI 只会以更快的速度批量复制出同样风格的低质量代码。

---

## 二、方法论主线：Matt Pocock 的 6 步工作流 + 多微服务端到端闭环

Matt Pocock 的开源工程 Skills 仓库在 GitHub 上已有 **342k+ Stars / 29.1k Forks**，社区认可度极高，按需组合的设计相对轻巧、可控、上手门槛低。

![Matt Pocock GitHub 仓库](/images/posts/enterprise-ai-native-engineering-workflow/02-matt-github.png)

仓库里其实有 20 多个 Skill，这里不贪多，只聚焦官网最核心的 **6 步主流程（The Main Flow）**——也就是「如何把一个业务需求，一步步转换成可靠的工程交付」，再加上我们在多微服务交易平台补齐的**真实环境端到端验证**：

- **Step 1 `/grill-with-docs`**（强制反过来拷问质疑你）→ **治盲猜 & 彩虹屁**
- **Step 2 `/to-spec`**（记忆外存 Issue Tracker）→ **Step 3 `/to-tickets`**（竖切进 Smart Zone）→ **Step 4 `/implement`**（TDD + Worktree）→ **治无状态 & 窗口上限**
- **Step 5 `/code-review`**（双轴独立审查）→ **Step 6 `e2e-verify`**（真实环境交硬证据）→ **治复制历史债 & 假单测**
- **Step 7 `/retro`**（死规矩装进物理安检门，改环境不只改代码）→ **治健忘反复踩坑**

![Matt Pocock The Main Flow](/images/posts/enterprise-ai-native-engineering-workflow/03-matt-main-flow.png)

---

## 三、逐环拆解：原版做法 × 多微服务本地化增强

### Step 1｜需求拷问：`/grill-with-docs`（即 `/grill-me` 的文档增强版）

**为什么要做这个 Skill？（反常识的起点）**
- 平时我们用 AI，习惯是「我下指令，AI 立刻干活」；
- 但让 AI 变靠谱的第一步恰恰相反：**先按住它别写代码，让 AI 当“面试官”反过来拷问你！**
- 因为写代码前，需求里藏着不少你自己都没意识到的模糊假设和术语歧义（实测一个中等需求，4 轮打包问出 40 多个细节决策问题很常见）。这些问题你不提前问出来，它们并不会消失——只会悄悄变成 AI 写代码时替你拍板的几十次盲猜。

**原版 5 步 Flow**：
1. **看现状查冲突**：先读仓库代码和现有领域词典 `GLOSSARY.md`，发现你用的词含糊、冲突或与代码对不上，立刻挑出来质疑；
2. **分轮次拷问**：按决策树逐轮追问前置已定的前沿问题——能从代码查到的事实 AI 自己查，业务拍板留给你；
3. **敲定写词典**：核心概念一旦确定，当场追加写进 `GLOSSARY.md`（只记定义，不写实现细节）；
4. **关键决策写 ADR**：只有满足特定条件（难逆转、脱离上下文会让人意外、有真实架构权衡）的重大决策，才记入 `docs/adr/`，普通小事直接跳过；
5. **共识确认后分流交接**：决策树走完、获你最终确认后按复杂度分流——复杂需求接 `/to-spec` 沉淀书面方案，简单需求直接进 `/implement` 快车道编码。

![Step 1 /grill-with-docs 核心流程](/images/posts/enterprise-ai-native-engineering-workflow/04-step1-grill-flow.svg)

**多微服务团队落地补充（为什么不能直接照搬？→ 复用已有知识库）**
- **原版假设 vs 多微服务现状**：Matt 面向单体项目，默认从零在仓库里维护 `GLOSSARY.md` 和 ADR 非常轻巧；但多微服务团队往往已经沉淀了一套跨仓业务知识库（`.harness/knowledge/`），包含领域术语、核心表结构分库分表架构和跨服务调用契约，不可能弃用现成资产从头再建一套。
- **补充做法**：不需要推翻 Matt 原版，只需在 `/grill-with-docs` 上配置接入已有知识库（**知识卡作线索、回当前代码自证**），一鱼两吃复用团队资产，让 AI 带着业务上下文提问，尽量避免低级外行题。

![多微服务落地补充：接入已有知识库](/images/posts/enterprise-ai-native-engineering-workflow/05-step1-knowledge-addon.svg)

---

### Step 2｜方案落盘：`/to-spec`

**为什么要建这个 Skill？（为什么不能聊完直接写代码？）**
- 刚刚在 `/grill` 里聊清了几十个关键问题，好不容易把所有边界和决策对齐了——可这些共识全锁在当前聊天窗口里。
- 复杂需求不可能在一个会话里一口气做完：对话一长，AI 就会滑出「Smart Zone」，开始健忘、串味、丢细节。
- `/to-spec` 的核心价值就是把聊天里的共识**「外部持久化」**——直接发布到团队的问题跟踪器（Issue Tracker，如 GitHub Issues / Jira）作为唯一真相源（Single Source of Truth）：既能让下一个干净的新会话无缝接手，又让人和 AI 看同一份文档，避免本地和系统两份不同步。

**原版 3 步 Flow**：
1. **零追问汇总共识**：不再反问用户，直接综合前面聊清的上下文，严格沿用仓库术语词典与已有 ADR；
2. **按模板写结构化 Spec**：包含问题陈述、方案、详尽用户故事、实现决策、测试方案与不做清单——**刻意不写具体文件路径和代码片段（防止代码一改就过期）**；
3. **直接发往 Issue Tracker 并打标**：发布到项目跟踪器并打上 `ready-for-agent` 标签，随时交接给下游的 `/to-tickets` 或 `/implement`。

![Step 2 /to-spec 核心流程](/images/posts/enterprise-ai-native-engineering-workflow/06-step2-to-spec.svg)

**多微服务团队落地补充（补齐官方缺失的 Jira 适配层）**
- **原版假设 vs 团队现状**：Matt 面向海外开源生态，开箱内置 GitHub Issues / GitLab 模板非常自然；但企业研发团队普遍使用 **Jira** 作为协作入口（且区分 Epic / Story 层级），直接照搬原版会因为没有开箱模板而卡壳。
- **补充做法**：利用官方留好的解耦配置口子，只需维护一份 `docs/agents/issue-tracker.md`（定义已有单更新、无单按体量建 Story/Epic、自动挂靠 Epic、写入前先经人确认），`/to-spec`、`/to-tickets`、`/implement` 全套原版 Skill 即可一配通吃、无痛追上游；直接把 Jira 作为唯一问题跟踪器，让产品/PMO 与 AI 新会话看同一份文档。

![多微服务落地补充：补齐 Jira 适配层](/images/posts/enterprise-ai-native-engineering-workflow/07-step2-jira-addon.svg)

---

### Step 3｜任务拆解：`/to-tickets`

**为什么要建这个 Skill？**
- 一份大 Spec 直接丢给 AI 一口气写完，上下文一定会撑爆 Smart Zone（约占窗口前 30%–40%），写到后半段顾头不顾尾、Bug 百出。
- `/to-tickets` 的核心思路一句话：**把大 Spec 切成一个个「端到端可跑通的垂直小切片（Tracer Bullets）」**——每张小单刚好装进一个干净窗口的 Smart Zone，既能独立验收，互不依赖的还能多 Agent 并行开发。

**原版 4 步 Flow**：
1. **读 Spec 找前置铺路项**：顺手识别能把后续改动变简单的前置小重构（“先让改动变容易，再做容易的改动”；改列名/共享类型等大范围改动则用「先加新 → 分批迁 → 删旧」渐进拆解）；
2. **按业务路径「竖着切」**：由 AI 按两条硬约束估算拆分——① 每张单打通 DB / 接口 / UI / 测试的最小端到端通路，做完就能演示验收；② 体量刚好装进一个全新干净窗口的 Smart Zone（**绝不按技术层横着切**）；
3. **显式标清依赖（`Blocked by`）**：标明哪张单被谁阻塞——无阻塞的单子可立刻多 AI 并行开工；
4. **先与人「对表」拍板，再按序发单**：发单前先列出清单请人核对（防拆太碎或太粗、核对依赖关系），人拍板后才按依赖顺序批量建单，交接给下游 `/implement` 逐单领走。

> **什么时候用？** 只有活儿大到需要跨多个会话或多 Agent 接力才拆单；如果一个窗口就能搞定，直接跳过这步去 `/implement`，别为了拆单而拆单。在业务 Story 已由产品/PMO 提前拆好的团队里，这一步适合用于研发侧在复杂 Story 内部拆「刚好落进 Smart Zone 的技术切片」。

![Step 3 /to-tickets 核心流程](/images/posts/enterprise-ai-native-engineering-workflow/08-step3-to-tickets.svg)

---

### Step 4｜编码实现：`/implement`

**为什么要建这个 Skill？**
- 很多人让 AI 一口气狂写几百行代码、最后再补测试——结果 AI 往往写出「照着自己实现反推的假单测」，看着全绿其实根本防不住 Bug，而且经常边写边顺手大重构把无关逻辑改炸。
- `/implement` 的核心就两件事：① **开干净新窗口留在 Smart Zone 内**；② **沿约定入口做 TDD「先红后绿」小步闭环**——每次只做一条最小切片，不写多余猜测逻辑，把重构严格留给下一环 `/code-review`。

**原版 4 步 Flow**：
1. **拉单确认（当前分支）**：若传入了工单编号，先去问题跟踪器拉取工单（及关联 Spec）并在开工前报出标题确认，指代不清就先问；直接在当前分支上开工（不会自动帮你切分支或建分支）；
2. **调用 `/tdd` 红绿交替实现**：在提前约定的公共验证入口（Seam）上，按「1. 写失败测试（红）→ 2. 写最小代码跑通（绿）」交替循环推进，过程中高频跑类型检查和单文件测试；只测行为不测内部细节，本环节不做顺手大重构；
3. **全量测试 + 先自动 commit**：写完后收尾跑一次全量测试套件确认无回归，通过后先自动 commit 到当前分支（把首次实现版存稳）；
4. **调 `/code-review` + 修完追加提交**：随后自动拉起 `/code-review` 基于提交审查代码，修复问题后再在上面追加一次 commit（实现提交与修复提交清晰分离）。

![Step 4 /implement 原版 4 步执行链](/images/posts/enterprise-ai-native-engineering-workflow/09-step4-implement.svg)

**多微服务团队落地补充（补齐分支管理与多仓并行隔离）**
- **原版假设 vs 多微服务现状**：Matt 面向单仓库开发，人顺手切好分支再跑 `/implement` 简单直接；但搬进多微服务团队，一个中等需求往往要同时改 5–6 个前后端仓库，每个仓库都有各自的环境分支——手动切分支既麻烦又极易切错基线，而放手让 Agent 自己敲 `git` 命令，又存在误改环境分支、反向合并或 `git reset --hard` 等高危风险。

![多微服务落地缺口对照](/images/posts/enterprise-ai-native-engineering-workflow/10-step4-gap.svg)

- **我们怎么补齐右侧两个框？**
  - 在 `/implement` 基础上叠加 **`Git Worktree` 物理隔离 + `git-guard` Hook 物理护栏**：按任务自动从 `master` 拉出独立分支并按规范命名，把同一个需求关联的多个微服务仓（如 `order + billing + admin + 前端`）归拢到独立 Worktree 目录，实现多需求多 Agent 并行开发不打架；
  - 用 `git-hooks/` 物理强约束卡死违规与高危操作（严禁从 `test`/`uat` 拉分支、严禁反向合入开发分支、拦截 `git reset --hard`）；
  - **额外红利**：打开单个需求的 Worktree 目录，IDE 的 Git 面板会自动把本次需求涉及的多个微服务改动与配套单测聚合在一处，改了哪些服务、每个文件的 `git diff` 一目了然，自查和验收极其直观。

![Git Worktree 多任务物理隔离](/images/posts/enterprise-ai-native-engineering-workflow/11-step4-worktree.svg)

![git-hooks 物理强约束目录](/images/posts/enterprise-ai-native-engineering-workflow/12-git-hooks.png)

---

### Step 5｜代码审查：`/code-review`

**为什么要建这个 Skill？**
代码写完、测试全绿，就能放心合了吗？远远不能！因为「代码写得是否规范」和「有没有把需求做对」根本是两码事：
- 代码规范 100 分，但把需求漏了一条边界或擅自加料 → **规范过了，需求挂了**；
- 需求完全对得上，但到处复制粘贴、过度抽象、违背项目约定 → **需求过了，规范挂了**。

更糟的是，如果直接让刚写完代码的主会话「自己审自己」，不但容易护短（上下文干扰），把两件事混在一起审还会互相掩盖。所以核心设计是：**拉起 2 个全新干净窗口的并行子 Agent，一条轴只盯规范，一条轴只盯需求，最后并排汇报、绝不混排打分。**

**原版 3 步 Flow**：
1. **主 Agent 做 3 项准备**：定范围（相对 `master` 的 `git diff` 与提交列表，空 diff 提前拦截）→ 找 Spec → 搜集仓库规范文档（如 `CODING_STANDARDS.md`）并打包《重构》12 条经典代码设计质量基线；
2. **并行派发给 2 个全新干净子 Agent（互不污染上下文）**：
   - **Standards 子 Agent（规范与质量轴）**：查仓库硬红线 + 12 条设计质量最佳实践，跳过 Linter/编译器已能查的机械项；
   - **Spec 子 Agent（需求还原度轴）**：对照原始 Spec 查三件事——漏做/只做一半、擅自加料（Scope Creep）、实现跑偏（每条必引 Spec 原文）；
3. **主 Agent 并排汇总输出**：2 个子 Agent 各自交回报告（各 ≤ 400 字），按 `## Standards` 和 `## Spec` 并排呈现，**故意不合并重排**（防止一轴掩盖另一轴）。

![Step 5 /code-review 双轴并行独立审查](/images/posts/enterprise-ai-native-engineering-workflow/13-step5-code-review.svg)

> **落地建议**：之前我们也尝试过做多个子 Agent 进行复杂对抗性审查，但日常跑下来偏重；大多数场景下，Matt 这套双轴原版已经很克制且够用——只需把团队编码规范维护在仓库文档里即可生效。如需更深度的运行时漏洞捕获，可参考文末 Claude Code 官方博客《Code Review for Claude Code》。

---

### Step 6｜端到端验证：`e2e-verify`（多微服务交易平台必补的一环）

**为什么要补这个流程？（4 个现实原因）**
截止到 Step 5（`/code-review`），Matt 原版的编码交付主链其实就走完了（核查他仓库全部 20 个工程 Skill，验证也确实止步于本地）。但搬进多微服务交易平台时，本地单测全绿、Code Review 通过，离功能在真实环境能放心交付还有很长一段距离：

1. **本地单测容易「既当裁判又当运动员」**：代码和单测都是 AI 写的，极易用 Mock 绕过真实逻辑，本地全绿不代表线上不炸；
2. **本地到测试环境链路很长**：中间横跨编译、构建打包、CI/CD 发布与配置注入（单服务发一次约 5 分钟），任一环节出错都会导致测试环境跑不起来；
3. **多微服务强依赖，本地环境难以还原**：跨服务 Feign 契约、多租户分库路由、真实库表数据与运营后台前端交互，只有部署到真实测试环境才能测全；
4. **高风险交易平台，必须真实跑通才放心交测流转**：涉及资金、积分与权益扣减，绝不凭 AI 嘴上说「改好了」就交测，必须先拿到研发侧真实跑通的硬证据。

![为什么必须补 Step 6](/images/posts/enterprise-ai-native-engineering-workflow/14-step6-why-e2e.svg)

这也与 Claude Code 官方 Verification 博文（《How the Claude Code team thinks about verification》）的核心结论完全一致：**在所有验证手段中，真实端到端（E2E）测试最难被 AI 欺骗，优先级最高。**

![Claude Code Verification 博文](/images/posts/enterprise-ai-native-engineering-workflow/15-claude-verification.png)

**`e2e-verify` 的 4 步取证闭环**：
1. **承接 Spec 测试方案并快速确认范围**：走过 `/to-spec` 的需求直接承接测试方案，细化为可执行的 `test`/`uat` E2E 用例清单（正例、边界反例及 UI 场景），人快速扫一眼确认无遗漏即可；
2. **准备真实数据（仅限 `test`/`uat`，绝不碰 `master` 生产）**：查只读 DB & ES 日志先确认新版已部署，再按用例匹配基础数据——有现成数据直接复用，没有就按用例构建；
3. **真实执行全链路**：后端调真实接口逐条跑完正反例；凡涉及 UI 交互的，直接调用浏览器子代理真实操作运营后台；
4. **交付可独立复核的「证据包」**：逐条输出**测试租户/业务单号 + 用例入出参 + 全链路 ES `traceId` + 浏览器操作截图 + 只读 DB 落库与余额核对**——审完证据包即可放心交付测试验收。

![Step 6 e2e-verify 4 步取证闭环](/images/posts/enterprise-ai-native-engineering-workflow/16-step6-e2e-flow.svg)

---

### Step 7｜复盘进化：`/retro`

**为什么要建这个 Skill？**
把 AI 想象成你请来的一位「聪明但健忘的实习生」：每次写完一个复杂需求，好不容易纠正了它找半天文件、踩环境坑、犯规范错——如果任务一结束就直接关掉窗口，下次开新会话，这位实习生照样一头撞进同一个坑！

`/retro` 的核心理念就一句话：**不要只修这一次的代码，要反过来修「AI 工作的工程环境」，让全团队的 AI 越用越顺手。**

**原版 4 步复盘 + 7 问找茬**：
1. **先看一遍“备忘录规矩”**：改配置前先读 `writing-for-agents`，免得把小本本越写越啰嗦；
2. **翻看刚才的“监控录像”**：回看本轮（或指定历史）聊天记录，找出哪里卡壳、绕弯路、犯了蠢；
3. **对照 7 个大白话问题自己“找茬”**：
   - **路牌清不清？（导航）**——找代码瞎转悠就补路径指路牌；
   - **有没有自动安检门？（自动化检查）**——犯了低级错却没自动报错拦住，优先装 Linter / Hook / CI；
   - **规矩该贴在哪？（编码标准）**——死规矩（禁用 API/语法红线）直接写进工具自动拦，别写进小本本；软规矩（风格与主观判断）放进 `CODING_STANDARDS.md` 交给审查 AI；
   - **小本本是不是太厚？（全局 `AGENTS.md`）**——总说明书太长就把具体规范挪出去瘦身；
   - **干活是不是太费钱？（工具经济性）**——优化笨重、废话多、狂烧 Token 的工具调用；
   - **有没有废话规矩？（无效指令 No-ops）**——写了跟没写一样、根本不起作用的规则直接删掉；
   - **我是不是“瞎子”？（信息获取）**——看不到日志/数据库只能干猜？给它开只读权限；
4. **按轻重缓急交一份“整改报告”**：把最要命的排最前面呈给人审阅，人拍板后再改仓库环境。

![Step 7 /retro 核心流程](/images/posts/enterprise-ai-native-engineering-workflow/17-step7-retro.svg)

> **核心设计洞察**：干活 AI 脑子最累 → `AGENTS.md` 只留精简路牌；质检 AI 只看 diff 最闲 → 拿厚《审查手册》挑刺。

---

## 四、总结：人用「Harness 闭环」驾驭概率模型

![终局：用确定的 Harness 闭环驾驭概率模型](/images/posts/enterprise-ai-native-engineering-workflow/18-harness-loop.svg)

大模型天生具有概率性，甚至会在模糊地带“瞎猜”；但工程师可以通过确定性的 7 步工程闭环（Harness）把概率模型稳稳框住，让交付质量与可控性显著提升。

这套 7 步流程本质上是相对标准、容易上手的“低垂果实”；真正的壁垒在于结合团队真实的微服务拓扑、知识库沉淀与测试环境，持续通过 `/retro` 打磨那套专属于你们的工程底座。

---

## 参考资料

1. **Lauren Tan (poteto)** — *All Code Is Slop (Except Mine)*（AI Engineer Code Summit 演讲，信任金字塔与高质量 AI 交付实践）：[YouTube 视频](https://www.youtube.com/watch?v=z8iNUEEKhvE)
2. **Matt Pocock** — *Skills For Real Engineers*（GitHub 342k+ Stars / 29.1k+ Forks）：
   - GitHub 开源仓库：[github.com/mattpocock/skills](https://github.com/mattpocock/skills)
   - 官网总览（The Main Flow）：[aihero.dev/skills](https://www.aihero.dev/skills)
   - `/grill-me` 文档：[aihero.dev/skills-grill-me](https://www.aihero.dev/skills-grill-me)
   - `/code-review` 文档：[aihero.dev/skills-code-review](https://www.aihero.dev/skills-code-review)
3. **Anthropic / Claude Code 官方博客**：
   - [Code Review for Claude Code](https://claude.com/resources/articles/code-review)（多 Agent 并行审查与误报验真）
   - [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)（端到端 E2E 测试优先级与验证闭环）
4. **Destructive Command Guard (`dcg`)**（开源 AI 编程安全 Hook 工具，毫秒级物理拦截破坏性命令）：[github.com/Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard)
