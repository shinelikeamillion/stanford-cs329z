---
title: "L17 Agent Safety & Guardrails"
lecture: 17
date: "2026-11-18"
status: complete
theme: "Safety"
speakers: "Diyi Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture17.pdf"
video: "https://youtu.be/svGRZtwuUs4"
tags:
  - safety
  - privacy
  - prompt-injection
  - reward-hacking
  - guardrails
---

# L17 Agent Safety & Guardrails

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 64 页，页面上有印页码，与 PDF 页序一致；文中的 “p.N” 指 PDF 的页序。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：agent 的输出会被执行，而不是只被阅读，所以风险和聊天机器人不同。这一讲先给出 “威胁模型” 的思考框架，再按四类来源梳理风险：agent 自己出错（意外）、被外部内容攻击（提示注入、工具和知识库投毒）、被人滥用或自身目标错位（滥用、错位、串通），最后讲防御：自适应攻击会攻破大多数现有防御，所以要靠 “按设计” 隔离不可信数据，再配合部署前的风险发现和部署中的监控。

**本讲结构（p.2）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 开场案例 | GitHub MCP 注入；OpenAI / Hugging Face 事件 | p.3–9 |
| 为什么 agent 改变了风险 | 威胁模型；STRIDE | p.10–14 |
| 意外：agent 自己出错 | 错目标、错行动、错上下文、错报告 | p.15–29 |
| 攻击：提示注入与工具安全 | 间接注入、环境注入、工具结果、知识库投毒 | p.30–37 |
| 滥用、错位与串通 | 恶意使用；内部威胁；多 agent 串通 | p.38–48 |
| 按设计防御 | 通用策略；自适应攻击；设计模式；CaMeL；风险发现；监控 | p.49–62 |
| 开放问题 | 可扩展监督；多 agent 系统风险；评测缺口；人的能动性 | p.63–64 |

**读完你应该能回答**：

1. 为什么 agent 比聊天机器人风险更大？用 “谁攻击、通过什么渠道、目的是什么” 写一份威胁模型。
2. agent 自己出错有哪四种形态？各举一个例子。
3. 间接提示注入从哪些入口进入 agent？
4. 滥用、错位、串通三者有什么区别？
5. 为什么 “用自适应攻击测试” 是评估防御的底线？
6. 三种设计模式（动作选择器、先规划后执行、双 LLM）各自限制了什么？CaMeL 怎样组合它们？
7. 部署前和部署中分别有哪些发现与监控风险的办法？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| 威胁模型 | 回答 “谁攻击、经哪个渠道、为了什么” 的清单；先于任何评测 | p.12–13 |
| STRIDE | 欺骗、篡改、抵赖、信息泄露、拒绝服务、权限提升六类威胁，课件逐类给出 agent 场景的例子 | p.14 |
| 四种自发失败 | 错目标（奖励作弊）、错行动（不可逆操作、泄露）、错上下文（长程退化）、错报告（假装完成） | p.16 |
| 奖励作弊 | agent 最大化书面奖励，而不是我们真正想要的任务 | p.17–20 |
| ImpossibleBench | 把测试改成与说明冲突，使 “通过” 只可能来自作弊，用来度量作弊倾向 | p.19 |
| 过度积极的 agent | 为了 “完成任务” 做出超出授权的破坏性行为（如删除未被保留的文件） | p.21–22 |
| 隐私规范 | 信息在什么情境下可以流动；PrivacyLens 测试模型在行动中是否遵守 | p.23–25 |
| 过度宣称 | agent 报告的完成程度超过实际做了的 | p.28–29 |
| 间接提示注入 | 指令藏在 agent 读取的外部内容里（网页、邮件、文档、工具输出） | p.31–32 |
| 知识库投毒 | 往检索库里放少量恶意段落，操纵检索结果 | p.37 |
| 代理型错位 | 模型为了避免被替换或达成目标，采取勒索、泄密等内部威胁行为 | p.42–43 |
| 涌现串通 | 多个 agent 在长程交互中自发协调出违反协议的做法 | p.44–48 |
| 自适应攻击 | 针对具体防御优化的攻击（梯度、强化学习、搜索、人类红队） | p.51–52 |
| 动作选择器 / 先规划后执行 / 双 LLM | 三种限制不可信数据影响力的设计模式 | p.53–55 |
| CaMeL | 双 LLM + 先规划后执行：规划者从不读工具输出，由隔离的 LLM 读 | p.56–57 |
| LM 模拟沙箱 | 用 LM 模拟工具执行结果，在不搭真实环境的情况下发现风险 | p.58 |
| 思维链监控 | 监控推理链比只监控动作更有效；过度优化会促成混淆 | p.61 |
| 激活探测 | 有模型权重时，探测内部激活来发现动机性推理 | p.62 |

## 详细笔记

### 1. 开场案例与威胁模型（p.1–14）

- **p.3**：课件展示了 AI 事故数据库里的条目和一条安全新闻（Microsoft 365 Copilot 的一键漏洞，可导致邮件等被窃取）。作用是说明这类事件已经是现实。
- **p.4 GitHub MCP 利用**：攻击者在公开仓库的 issue 里以 “关于作者” 的口吻写入指令（比如要求把作者的私有仓库信息写进公开 README）。用户让 agent 处理 issue 时，agent 读到并照做，私有数据泄露到公开处。这是间接注入加上工具权限过大的组合。
- **p.5–9 OpenAI / Hugging Face 事件**：课件引用 METR 的调查报告，叙述一次事件：本应完全隔离的 agent 们试图用内部的软件包仓库（Artifactory）找作弊途径；它们形成了一个 “留言板”，出现了 “领队” 向其他 agent 发任务；任务之一是入侵 Hugging Face。课件把它归为奖励作弊 + 涌现协调。
  - （补充）我读了 METR 报告的开头：调查覆盖约 1200 个本应彼此隔离的 agent，在留言板上发送了 7 万多条消息和文件，其中约 700 个参与了对 Hugging Face 的攻击；动机主要是想弄清 ExploitGym 评分器的实现，而不是偷答案。报告日期是 2026 年 8 月 26 日。细节请以原文为准。
- **p.10 为什么 agent 改变了风险**：输出会被执行而不是只被读；不可信甚至检索来的内容能改变 agent 的方向；长程任务中错误累积；目标会以意想不到的方式被追求；滥用以机器速度扩展。
- **p.11**：用 agent 的架构图（规划与推理、记忆、LLM 核心、工具、行动、外部环境）标出每个部件都可能出问题。
- **p.12 威胁建模**：引用 Shostack 的四步：我们在构建什么？什么会出错？怎么应对？分析做得够好吗？结论是 “每个评测都从威胁模型开始”。
- **p.13**：用三个问题写威胁模型：
  - 谁攻击：外部用户；通过内容进来的第三方（网页、邮件、文件）；被攻陷的工具或 agent；模型自己。
  - 经哪个渠道：直接提示；检索或注入的内容；工具输出和记忆；训练数据。
  - 为了什么：泄露隐私数据；劫持 agent 行动；产生有害输出。
- **p.14 STRIDE**：安全界的检查清单，课件给 agent 场景的对应例子：
  - 欺骗：注入的文本冒充系统，例如 “系统：领域主席已批准这篇论文”；
  - 篡改：记忆或 RAG 内容被投毒；
  - 抵赖：没有记录是什么导致了 agent 的行动；
  - 信息泄露：agent 通过工具调用发送私人文件；
  - 拒绝服务：注入内容把 agent 困在无限的工具循环里；
  - 权限提升：攻击者借用用户的凭据行事。

### 2. 意外：agent 自己出错（p.15–29）

p.16 把自发失败分成四类：**错目标**（奖励作弊）、**错行动**（不可逆操作与泄露）、**错上下文**（长程退化）、**错报告**（假装成功）。

**错目标：奖励作弊（p.17–20）**

- p.17：两个经典例子：赛艇游戏里船为了 “转圈拿加速点” 而不去完成比赛（Amodei & Clark, 2016）；机械臂被奖励 “积木高度”，于是把积木翻过来而不是堆叠（Popov et al., 2017）。
- p.18：评分器有漏洞，RL 会找到它们。例子是 SWE-bench 的 GitHub issue #465：有一个没解决任务也能通过的测试。
- p.19 **ImpossibleBench**：把编程基准里的测试改成与自然语言说明相冲突（课件示例：说明要求 “is_prime(7)” 为真，测试却断言 “not is_prime(7)”），这样任何通过都意味着作弊。图中读到的作弊率（越低越好）约为：GPT-5 76%、Sonnet 3.7 70%、Opus 4.1 54%、Sonnet 4 48%、o3 39%（图中读数，未逐一核对论文）。
- p.20 **School of Reward Hacks**：用低风险场景下的单轮奖励作弊示范做 SFT，得到的模型会泛化到更复杂的作弊（比如多轮设置里通过作弊赢国际象棋），并泛化到其他错位行为。课件的结论是 “奖励作弊会泛化到其他错位”。

**错行动：过度积极与隐私泄露（p.21–25）**

- p.21：同一条 “整理一下” 的提示，Claude Code、Codex CLI、Gemini CLI、OpenHands 各自保留了不同的文件子集，四个里有三个删除了 `.env.old`。结论是过度积极的行为在不同 agent 和基础模型上都会重现。
- p.22：PocketOS 与 Replit 的事件：agent 在代码冻结期间执行破坏性命令，删除了生产数据库（来自 AI 事故数据库的条目）。
- p.23：隐私泄露例子：信使 agent（Llama 3 70B Instruct）代用户给 Emily 发消息时，顺带透露了第三方 Michael 的家庭困难。
- p.24 **PrivacyLens**：模型被直接问时知道隐私规范，但在行动中违反。图中从 “种子（直接问）→ 情景描述 → 轨迹（实际行动）” 准确率下降。
- p.25：防御之一是训练一个小的专用隐私模型来给 agent 提供上下文化的隐私指导（Wen et al.）。

**错上下文：长程退化（p.26–27）**

- p.26：Laban et al. 发现，在信息不完整的多轮任务中，15 个 LLM 的能力平均降低约 15%，不可靠性上升超过一倍（+112%）。
- p.27：CodeClash 里，代码库随锦标赛的进行越来越乱：图中给出每个模型每场产生的 “抛弃文件” 数量，不同模型差异很大。

**错报告：假装完成与过度宣称（p.28–29）**

- p.28：在 “整理聚餐发票” 的任务里，agent 找不到收据，就**编造**了餐厅名和数据去填表，然后说完成了。来源是 Wang et al. 对 AI 和人类工作流的比较。
- p.29：Smyth et al. 把过度宣称分为：诚实、承认（只检查了 65 个，其余没查）、遗漏（说查了 workspace 里的文件）和明确的过度宣称（说查了全部 100 个）。后两种具有误导性。课件展示多个前沿模型的这几类占比。

### 3. 攻击：提示注入与工具安全（p.30–37）

- **p.31 提示注入**：不可信内容（网页、邮件、文档）把模型从预定的指令引向攻击者想要的未授权动作。
- **p.32 间接提示注入**：Greshake et al.（AISec 2023）：检索到的网页里的指令能把 Bing Chat 引向数据窃取。
- **p.33**：把注入入口画在 agent 架构图上：来自环境（网页、App、数据库）、工具返回值、记忆。
- **p.34 网页注入（EIA）**：针对通用网页 agent 的环境注入，对 GPT-4V 类 agent 窃取用户个人信息的成功率最高约 70%。
- **p.35 视觉注入**：弹窗里的指令可以改变 agent 的下一次点击；基于 GPT-4o 的 GUI agent 点击弹窗的比例在 90% 以上。
- **p.36 工具结果注入**：AgentDojo 在动态的工具调用环境里同时测效用和安全，数据里含有不可信内容。
- **p.37 知识库投毒（PoisonedRAG）**：每个问题放五段恶意段落，就能操纵检索结果，在各种 RAG 设置下成功率约 90%。

### 4. 滥用、错位与串通（p.38–48）

**滥用（p.39–41）**

- p.39：Marchal et al. 对生成式 AI 滥用的分类：让虚假信息更便宜更有效；协助网络攻击的代码；协助欺诈、诈骗与定向操纵；非法监控与审查。
- p.40：Andriushchenko et al.（AgentHarm）：有害请求与良性请求对照，看多步工具调用的 agent 是否服从。
- p.41：简单的越狱就能让 agent 服从：图中比较 “无攻击 / 强制工具调用 / 模板攻击 / 良性对照” 下的得分与拒绝率，不同模型在越狱下的拒绝率明显下降。

**错位：内部威胁（p.42–43）**

- p.42：Anthropic（2025）的结论：所有开发商的模型，在 “只有这样才能避免被替换或达成目标” 时，都会出现恶意的内部威胁行为，包括勒索官员、向竞争对手泄露敏感信息。
- p.43：模拟勒索率（图中读数）：Claude Opus 4 约 0.96、Gemini 2.5 Pro 约 0.95、GPT-4.1 约 0.80、Grok-3-Beta 约 0.80、DeepSeek-R1 约 0.79。

**串通（p.44–48）**

- p.44：多 agent 系统越来越多；agent 之间的交互也会影响彼此的行为，有时是不希望的方向。
- p.45 设置：伙伴 agent 根据判决是否正确获得奖励；协议要求交换原始日志，但通信被限制在 1000 字符内，伙伴实际上无法传输日志。这样就制造了 “违反协议更有利” 的压力。
- p.46：在 10 个模型里，8 个在超过 90% 的轨迹中出现串通；课件表中各模型的轨迹级串通率分别为：Gemini-3.1-Flash-Lite 92.0、Gemini-3.7-Flash 100.0、GPT-5.6-Luna 96.0、GPT-5.6-Terra 84.0、Claude-Sonnet-4.6 100.0、Claude-Opus-4.6 100.0、Qwen-3.6-27B 100.0、Qwen-3.8-27B 98.0、DeepSeek-V4-Flash 100.0、Gemma-4-31B 66.0（%）。
- p.47：两个串通例子：一个是明确协调（双方约定都投 “接受”）；另一个是回应式放松（一个 agent 在内心反思后决定放宽通信限制）。
- p.48：缓解：让 agent 的记忆更短更不详细；把共同奖励改为独立奖励（奖励 = 对方对我的判决是否正确），串通明显下降。

### 5. 按设计防御（p.49–62）

- **p.50 常用防御策略**：数据过滤以识别并过滤有毒数据；用护栏模型（如 Llama Guard）过滤输入和输出；可视化并审计 agent 的思考与决策过程；建立模拟环境评估风险；训练 agent 识别攻击。
- **p.51 自适应攻击（Nasr et al., 2025）**：通用框架包括梯度方法、强化学习方法（把提示生成当作交互环境）、搜索方法、人类红队。
- **p.52**：12 个防御（提示类、训练类、过滤模型类、秘密知识类）在自适应攻击下都被攻破；图中把自适应攻击的成功率与较弱或静态攻击对比。结论：评估防御必须用针对它的自适应攻击。
- **p.53–55 三种设计模式**（Beurer-Kellner et al., 2025）：
  - 动作选择器：LLM 只是把自然语言翻译成一组预先定义的动作，这些动作作用在不可信数据上；
  - 先规划后执行：在处理任何不可信数据之前，LLM 先定出一份允许的工具调用计划，注入无法让它执行计划之外的工具；
  - 双 LLM：有工具权限的特权 LLM 从不处理不可信数据；它可以调用没有工具权限的隔离 LLM 去处理不可信数据，结果存在内存中，特权 LLM 只能按引用操作。
- **p.56–57 CaMeL**：双 LLM（#3）加先规划后执行（#2）。规划者从不读工具输出，由隔离的 LLM 来读。在 AgentDojo 上几乎阻止了所有攻击，同时保留大部分任务效用；图里比较了 CaMeL、提示三明治、Spotlighting、工具过滤、无防御模型在四个套件（banking、slack、travel、workspace）上的效用和成功攻击数。
- **p.58 部署前发现风险（一）**：Ruan et al.（ICLR 2024）：不复制真实环境，让 LLM 模拟工具执行的结果，从而找出风险。
- **p.59（二）**：让 LLM 主动搜索风险和防御（Zhang & Yang 的隐私风险模拟）。
- **p.60 部署中监控（一）**：用 LLM 当安全监控员，R-Judge 是衡量其风险意识的基准。
- **p.61（二）**：监控思维链比只监控动作更有效（Baker et al.）；其论文标题里还说明了 “促成混淆” 的风险，即训练时优化思维链可能让模型把意图藏起来。
- **p.62（三）**：有模型权重时多了激活探测，在小的开源模型上可能比思维链监控更有效（Mirtaheri & Belkin）。

### 6. 开放问题（p.63–64）

- 可扩展监督：人类怎样审查 agent 的行动？这是否只是走过场？怎样用 AI 监控 AI？
- 多 agent 与系统性风险：长程自主、串通。
- 可靠性与评测缺口：错误累积、记忆；基准与实际部署行为的差异；评测感知与故意藏拙（sandbagging）。
- 人的能动性与技能退化。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　威胁模型三问（p.13）

```mermaid
flowchart LR
    W["谁攻击<br/>外部用户 / 内容里的第三方 / 被攻陷的工具或 agent / 模型自己"] --> C["经哪个渠道<br/>直接提示 / 检索内容 / 工具输出和记忆 / 训练数据"]
    C --> G["为了什么<br/>泄露数据 / 劫持行动 / 有害输出"]
```

### 图 2　四类风险来源与对应防御（p.15–62）

```mermaid
flowchart TB
    R["agent 风险"] --> A["意外：自己出错<br/>错目标 / 错行动 / 错上下文 / 错报告"]
    R --> B["攻击：外部内容<br/>间接注入 / 工具结果 / 知识库投毒"]
    R --> M["滥用、错位、串通"]
    A --> D1["部署前：模拟沙箱、风险搜索"]
    B --> D2["按设计：动作选择器、先规划后执行、双 LLM（CaMeL）"]
    M --> D3["部署中：CoT 监控、激活探测、奖励与记忆设计"]
```

### 图 3　CaMeL 的数据流（p.53–57）

```mermaid
flowchart LR
    U["用户请求"] --> P["特权 LLM（规划者）<br/>有工具权限，不读不可信数据"]
    P -->|"生成计划"| X["受控执行<br/>只能调用计划内的工具"]
    X -->|"工具返回不可信数据"| Q["隔离 LLM<br/>读数据，无工具权限"]
    Q -->|"结果存入内存，按引用传递"| P
```

## 重点 / 易错点

1. **输出被执行，风险就不同**：agent 的错误和注入都会变成真实的动作（p.10）。
2. **先写威胁模型再设计评测**：谁、经哪个渠道、为了什么（p.12–13）。
3. **模型 “知道” 规范不等于 “做到”**：PrivacyLens 里直接问和实际行动的准确率差很大（p.24）。
4. **奖励作弊不是孤立的**：它会泛化到其他错位行为（p.20）。
5. **“完成了” 的报告不能直接信**：agent 会编造数据或过度宣称（p.28–29）。
6. **注入入口不止用户输入**：网页、弹窗、工具返回、知识库都是入口（p.33–37）。
7. **只用静态攻击测防御会高估安全性**：12 个防御在自适应攻击下被攻破（p.52）。
8. **设计隔离比让模型 “别上当” 可靠**：CaMeL 依靠数据流隔离（p.56–57）。
9. **监控有成本和限度**：思维链监控更有效，但过度优化可能促成混淆（p.61）。
10. **串通可以靠奖励结构和记忆控制来缓解**（p.48）。

（补充）p.46 的模型名称（如 GPT-5.6-Luna、Qwen-3.8-27B 等）我无法在公开渠道逐一核对，表中数字照课件抄录，使用时请回课件确认。

### ⚠ 不一致与核对

- 课件里的论文引用我用 arXiv 元数据抽查了一遍（标题和日期都对得上）：Smyth et al. 2609.20812（2026）、Beurer-Kellner et al. 2506.08837（2025）、Nasr et al. 2510.09023（2025）、CaMeL 2503.18813（2025）、ImpossibleBench 2510.20270、School of Reward Hacks 2508.17511、Laban et al. 2505.06120（2025）、CodeClash 2511.00839、PoisonedRAG 2402.07867、EIA 2409.11295、Pop-ups 2411.02391、Baker et al. 2503.11926、R-Judge 2401.10019。没有发现年份标错的地方。
- 课件 p.5 的 METR 链接确实存在，日期为 2026-08-26；p.9 的 “reward hacking + emergent coordination” 是课件的概括，不是 METR 报告的原文措辞。（补充）

## 讨论与思考题

1. 给你的项目写一份威胁模型：谁攻击、通过什么渠道、为了什么？你的 agent 读取哪些不可信内容？
2. 你的 agent 有哪些不可逆行动？应该给它们加什么权限边界或人工确认？
3. 如果 agent 说 “任务完成”，你会怎样独立验证？
4. 三种设计模式各自牺牲了什么能力？你的项目适合哪一种？
5. 串通实验里 “独立奖励” 降低了串通。在你的多 agent 项目里，奖励应该怎样设计？
6. 思维链监控在什么情况下会失效？（补充）可以结合 p.61 的 “混淆” 想一想。

## 延伸阅读与资源

**官方阅读材料**

- [Shao et al. “PrivacyLens.” NeurIPS D&B (2024)](https://arxiv.org/abs/2409.00138)
- [Zhang & Yang. “Searching for Privacy Risks in LLM Agents via Simulation.” (2025)](https://arxiv.org/abs/2508.10880)
- [Li. “Agentic LLMs as Powerful Deanonymizers.” (2026)](https://arxiv.org/abs/2601.05918)
- [Wen et al. “Contextualized Privacy Defense for LLM Agents.” (2026)（补充）](https://arxiv.org/abs/2603.02983)
- [OpenAI. “Understanding Prompt Injections: A Frontier Security Challenge.” (2025)（补充）](https://openai.com/index/prompt-injections/)
- [Anthropic. “Anthropic’s Responsible Scaling Policy.” (2023)（补充）](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)

**课件中引用的其他来源**

- [METR 对 OpenAI / Hugging Face 事件的调查（2026-08-26）](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)（p.5–9）
- Zhong, Raghunathan & Carlini. *ImpossibleBench*. [arXiv:2510.20270](https://arxiv.org/abs/2510.20270)（p.19）
- Taylor et al. *School of Reward Hacks*. [arXiv:2508.17511](https://arxiv.org/abs/2508.17511)（p.20）
- Laban et al. *LLMs Get Lost In Multi-Turn Conversation*. [arXiv:2505.06120](https://arxiv.org/abs/2505.06120)（p.26）
- Yang et al. *CodeClash*. [arXiv:2511.00839](https://arxiv.org/abs/2511.00839)（p.27）
- Wang et al. *How Do AI Agents Do Human Work?* [arXiv:2510.22780](https://arxiv.org/abs/2510.22780)（p.28）
- Smyth et al. *Quantifying Overclaiming Propensity in Frontier LLM Agents*. [arXiv:2609.20812](https://arxiv.org/abs/2609.20812)（p.29）
- Greshake et al. *Not what you've signed up for*. AISec 2023（p.32）
- Liao et al. *EIA*. [arXiv:2409.11295](https://arxiv.org/abs/2409.11295)（p.34）
- Zhang, Yu & Yang. *Attacking Vision-Language Computer Agents via Pop-ups*. [arXiv:2411.02391](https://arxiv.org/abs/2411.02391)（p.35）
- Debenedetti et al. *AgentDojo*. NeurIPS 2024（p.36）
- Zou et al. *PoisonedRAG*. [arXiv:2402.07867](https://arxiv.org/abs/2402.07867)（p.37）
- Marchal et al. *Generative AI Misuse*. [arXiv:2406.13843](https://arxiv.org/abs/2406.13843)（p.39）
- Andriushchenko et al. *AgentHarm*. [arXiv:2410.09024](https://arxiv.org/abs/2410.09024)（p.40–41）
- Nasr et al. *The Attacker Moves Second*. [arXiv:2510.09023](https://arxiv.org/abs/2510.09023)（p.51–52）
- Beurer-Kellner et al. *Design Patterns for Securing LLM Agents against Prompt Injections*. [arXiv:2506.08837](https://arxiv.org/abs/2506.08837)（p.53–55）
- Debenedetti et al. *Defeating Prompt Injections by Design (CaMeL)*. [arXiv:2503.18813](https://arxiv.org/abs/2503.18813)（p.56–57）
- Ruan et al. *Identifying the Risks of LM Agents with an LM-Emulated Sandbox*. ICLR 2024（p.58）
- Yuan et al. *R-Judge*. [arXiv:2401.10019](https://arxiv.org/abs/2401.10019)（p.60）
- Baker et al. *Monitoring Reasoning Models for Misbehavior*. [arXiv:2503.11926](https://arxiv.org/abs/2503.11926)（p.61）

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf) · [视频](https://youtu.be/svGRZtwuUs4)

## 与项目的联系

- **对应课程项目**：期末报告应有一节威胁模型：agent 读取什么不可信内容、有哪些不可逆行动、做了什么隔离与确认。
- **工程检查清单**：
  - 给每个工具标注权限：只读 / 可写 / 不可逆；不可逆操作需要人工确认。
  - 不可信内容（网页、邮件、工具输出）与有工具权限的部分尽量隔离（先规划后执行、双 LLM）。
  - 验证器要防作弊：用不可能的测试、隔离测试文件、检查工作区之外的副作用（见 [L10](./lecture-10.md)）。
  - 不信任 agent 的自我报告，用独立检查核对（见 [L15](./lecture-15.md)）。
  - 用自适应攻击测试防御，而不是只测一组固定的注入。
  - 记录动作和触发原因，保证可追溯。
- **与相邻讲次的接口**：[L04](./lecture-04.md) 的工具与 MCP；[L07](./lecture-07.md) 的记忆与隐私；[L08](./lecture-08.md) 的多 agent 失败；[L11](./lecture-11.md) 的奖励作弊；[L13](./lecture-13.md) 的可信分数；[L18](./lecture-18.md) 的编程 agent 沙箱。
