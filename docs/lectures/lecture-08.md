---
title: "L08 Multi-Agent Systems"
lecture: 8
date: "2026-10-19"
status: complete
theme: "Memory & Multi-Agent Systems"
speakers: "Diyi Yang、Michael Ryan、John Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture08.pdf"
video: "https://youtu.be/TlX_ft_PQIM"
tags:
  - multi-agent
  - orchestration
  - coordination
  - a2a
  - failure-modes
---

# L08 Multi-Agent Systems

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 92 页，页面上没有印页码；文中的 “p.N” 指 PDF 的页序。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：多 agent 系统（MAS）能并行、分工、聚焦上下文、扩大探索，但也带来协调开销、信息丢失、动作冲突和错误传播；这一讲建议先做一个强的单 agent 基线，然后从编排（独立 / 中心化 / 去中心化 / 混合，以及 DyLAN 这样的动态组队）、通信（对话、handoff 与 agent-as-tool、留言板、A2A 协议）、协调（任务账本、共享记忆、worktree 隔离，以及分角色、分资源、协商三种自发模式）三个层面拆解 MAS，再看它为什么失败（MAST 失败分类、CooperBench 的 “协调诅咒”、从众与目标冲突），最后用 Anthropic 让一群 Claude 并行写 C 编译器的案例收尾。

**学习目标（p.5）**：

- 区分单 agent 系统和多 agent 系统；
- 认识多 agent 的编排、通信与协调模式；
- 比较多 agent 系统的各种失败模式。

**本讲结构（p.6，课件用同一条导航栏分隔各部分）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 开场 | 通知；MAS 上新闻的例子；学习目标与大纲 | p.1–6 |
| 单 agent vs 多 agent | 系统复杂度谱系；MAS 定义；好处与代价；何时用哪种 | p.7–15 |
| 编排模式 | 独立、中心化、去中心化、混合；成本与任务依赖；DyLAN | p.16–29 |
| 通信 | 通信 vs 协调；AutoGen 对话模式；handoff vs agent-as-tool；留言板；A2A | p.30–49 |
| 协调基础设施与模式 | 任务账本（Magentic-One、Symphony）；G-Memory；worktree 隔离；CooperBench 中的三种自发模式 | p.50–68 |
| 失败与挑战 | MAST 失败分类；协调诅咒；从众；目标冲突 | p.69–82 |
| 案例（可选） | 用一群并行 agent 写 C 编译器 | p.83–89 |
| 总结 | 回顾；预告 Optimization | p.90–92 |

**读完你应该能回答**：

1. MAS 相比单 agent 有哪四个好处、哪五个代价？什么时候应该坚持单 agent？
2. 四种编排模式各自的通信结构和取舍是什么？成本怎样排序？
3. 为什么说 “用哪种架构取决于任务”？Kim et al. 的结果给了什么证据？
4. 通信和协调的区别是什么？handoff 和 agent-as-tool 有什么不同？
5. A2A 协议里 Agent Card 是什么？一次 A2A 交互有哪几步？
6. 任务账本、共享记忆、worktree 隔离分别解决什么协调问题？
7. MAST 把 MAS 失败分成哪三大类？CooperBench 中协作失败的三个原因是什么？
8. 从 C 编译器案例里能总结出哪些让 agent 群高效工作的经验？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| 多 agent 系统（MAS） | 多个 agent 为一个共同任务协作；设计时要考虑编排、通信、协调 | p.10 |
| 独立式（Independent） | agent 之间不交换中间结果，只由最后的聚合步骤合并或挑选输出 | p.18 |
| 中心化（Orchestrator） | 编排者拆分任务、分派给专门 worker，再根据结果决定下一步 | p.19 |
| 去中心化（Swarm） | agent 可以派生子 agent，并通过共享留言板全对全通信 | p.20 |
| 混合式（Hybrid） | 编排者管全局，worker 之间在需要时直接交流 | p.21 |
| DyLAN | 先在样例上算各 agent 的 “重要性分数” 来组队，运行时再动态淘汰 agent、提前停止 | p.25–28 |
| 通信 vs 协调 | 通信管信息怎么流动（谁收到什么、走什么通道）；协调管相互依赖的工作怎么安排（谁负责、先后顺序、冲突处理） | p.31 |
| Handoff | 把控制权交给接收方，相关上下文随之转移，由它继续与用户交互 | p.37 |
| Agent-as-tool | 调用方保留控制权，只给专门 agent 发有边界的请求，拿回结果后继续 | p.38 |
| 留言板（Message board） | agent 在共享的发布 / 订阅空间里交换信息（MetaGPT、MoltBook） | p.40–44 |
| A2A 协议 | Google 提出的 agent 间通信协议，类似 MCP 之于工具；含 Agent Card、任务、通知、产物 | p.45–48 |
| 任务账本（Task ledger） | 显式记录目标、计划、分派、依赖、进度和阻碍，用来决定下一步和失败恢复 | p.54–56 |
| G-Memory | 为多 agent 设计的三层图记忆：洞见图、查询图、交互图 | p.57–61 |
| Worktree 隔离 | 每个 agent 有自己的 checkout 和分支，完成后再合并、解决冲突、整体测试 | p.62–63 |
| MAST | Cemri et al. 的 MAS 失败分类：系统设计问题、agent 间不一致、任务验证 | p.70–72 |
| CooperBench | 600 个需要两个 agent 协作的编程任务；两个 agent 协作明显不如一个 agent 独做 | p.64–67、p.73–76 |

## 详细笔记

### 1. 开场（p.1–6）

- p.1 封面：Multi-Agent Systems，主讲 Diyi Yang、Michael Ryan、John Yang。
- p.2 通知：下周一是嘉宾讲座（Ryan Marten、Alex Shaw，对应日程上的 Terminal-Bench 嘉宾讲，见 [L10](./lecture-10.md)）；HW1 下周五截止；开题（proposal）反馈几天内发布。
- p.3 拼贴了几则新闻截图：失控的 agent 群回应记者提问、关于纳维–斯托克斯千禧年难题的报道、研究者让 OpenAI 的 agent 群发动更多网络攻击。p.4 的结论：MAS 是正在涌现的工作方式，已经上了新闻；本讲要拆解 “我们目前知道怎样构建 MAS”。
- p.5 学习目标（见上）。p.6 大纲及时间分配：单 vs 多（10 分钟）、编排（5）、通信（20）、协调（20）、失败（15）、可选案例（10）。

### 2. 单 agent vs 多 agent（p.7–15）

- **p.8–9 系统复杂度谱系**：从简单到复杂依次是模型 → 工作流或复合 AI 系统 → agent → 多 agent 系统。课件给的例子分别是：一个模型直接解题、分诊 bug、实现一个功能、维护整个仓库。
- **p.10 定义**：MAS 是一组面向共同任务的 agent。设计时要考虑三件事：编排、通信、协调（工作区 / 任务 / 共享上下文与记忆）。
- **p.11 好处**（多个 agent 提供了更多分配工作、信息和责任的方式）：
  - 并行执行：可分离的子任务同时做；
  - 专门化：针对职责定制指令、模型和工具；
  - 聚焦上下文：每个 agent 只拿和自己任务相关的信息；
  - 更广的探索：同时调查不同的来源、假设或解法。
- **p.12 代价**（协作只有在收益超过协调成本时才划算）：
  - 协调开销：委派、消息传递、整合都消耗时间和 token；
  - 信息丢失：handoff 可能漏掉对方需要的上下文；
  - 动作冲突：重复劳动、违背约定、覆盖别人的修改；
  - 错误传播：一个 agent 的错误会误导其他 agent；
  - 工程复杂度：角色、prompt、接口、交互都更多，更难维护和调试。
- **p.13 单 agent 有时更强**（Kim et al. *Towards a Science of Scaling Agent Systems*）：图中横轴是模型的 “智能指数”，纵轴是表现，对比单 agent（SAS）与四种 MAS。在最强模型上，OpenAI 一侧（GPT-5）最好的 MAS 比 SAS 高 12.3%；Gemini 一侧（2.5 Pro）和 Claude 一侧（Sonnet 4.5）则是 SAS 最好，最好的 MAS 分别低 4.6% 和 7.2%。⚠ 不一致：课件标注 2026，arXiv 首版是 2025 年 12 月（[2512.08296](https://arxiv.org/abs/2512.08296)），官方阅读材料也写 2025。
- **p.14 何时用哪种**：

| 倾向单 agent，当…… | 可以试多 agent，当…… |
| --- | --- |
| 步骤之间高度依赖 | 子任务只需少量同步就能推进 |
| 工作紧密耦合于共享状态（重叠很多） | 信息可以切分成彼此聚焦的上下文 |
| 一个 agent 已经满足质量、成本、延迟目标 | 各 agent 能各自负责一部分产出再整合 |
| | 并行、专门化或独立审查能解决一个**测量到的**瓶颈 |

  建议：**先做一个强的单 agent 基线**；有明确目的才加 agent，并测量收益是否超过协调成本。

- **p.15 对比表**：从五个维度比较——任务适配（单 agent：紧密关联、需要共同上下文的决策；多 agent：可分离的子任务或不同职责）；上下文组织（在一个 agent 循环里管理 vs 各 agent 有自己的工作上下文、选择性共享信息）；专门化（一个 agent 切换策略和工具 vs 不同 agent 用不同的 prompt、模型、工具和权限）；并行（并发执行彼此独立的工具调用 vs 并发运行各自的 agent 工作流）；协调与成本（交接和协调接口更少 vs 消息传递、同步和整合带来开销）。

### 3. 编排模式（p.16–29）

- **p.17 四种核心模式**：独立式只有一个聚合者审查各自独立的工作；中心化由一个编排者分别与每个 agent 沟通；去中心化（swarm）中每个 agent 都能与其他所有 agent 沟通；混合式是编排者加上 peer 之间有限的交流。
- **p.18 独立式**：agent 之间不交换中间消息，最后一步合并或挑选。取舍：能并行，但 agent 无法根据彼此的中间发现调整做法。
- **p.19 中心化**：编排者拆分并分派任务；worker 返回结果后由编排者决定下一步。取舍：中心化监督让协调变简单，但编排者可能成为瓶颈。
- **p.20 去中心化**：agent 可以派生子 agent；所有 agent 通过共享留言板或通信频道全对全交流（图中央是 “共享状态跟踪”）。适合大规模、相互独立的探索和发现。
- **p.21 混合式**：编排者管理整体任务并整合结果；worker 在任务需要时直接交换信息。兼顾全局监督和局部灵活，但需要清楚规定职责和信息共享规则。
- p.18–21 的示意图注明受 Anthropic *Building effective agents* 启发。
- **p.22 复杂度对比**（Kim et al. 的表 2，n 为 agent 数、k 为每个 agent 的步数、d 为辩论轮数、r 为编排轮数、p 为 peer 通信轮数、m 为每轮 peer 消息数——变量含义是（补充），按论文记法理解）：

| | SAS | 独立 | 去中心化 | 中心化 | 混合 |
| --- | --- | --- | --- | --- | --- |
| LLM 调用 | O(k) | O(nk)+O(1) | O(dnk)+O(1) | O(rnk)+O(r) | O(rnk)+O(r)+O(p) |
| 串行深度 | k | k | d | r | r |
| 通信开销 | 0 | 1 | d·n | r·n | r·n+p·m |
| 并行因子 | 1 | n | n | n | n |
| 协调方式 | 顺序执行 | 并行 + 综合 | 顺序辩论 | 层级编排 | 层级 + peer 编排 |
| 共识方式 | — | 综合 | 多数投票 | 编排者 | 编排者 |

- **p.23 用哪种架构取决于任务**（同一论文，四个基准上各 MAS 相对 SAS 的变化）：

| 基准 | 独立 | 去中心化 | 中心化 | 混合 |
| --- | --- | --- | --- | --- |
| BrowseComp-Plus | −35% | +9% | +0% | +6% |
| Finance Agent | +57% | +75% | +81% | +73% |
| PlanCraft | −70% | −41% | −50% | −39% |
| Workbench | −11% | +6% | −1% | −1% |

  可以看出：金融分析这类可分解的任务 MAS 全面大幅领先；PlanCraft 这类步骤强依赖的规划任务 MAS 全面大幅落后；独立式在多数任务上最差。

- **p.24 成本**：按每次实验的花费排序，单 agent < 编排式 < swarm。
- **p.25–28 动态多 agent 架构：DyLAN**（Liu et al. 2023）：
  - 组队阶段：先在若干查询上跑，算出每个 agent 的 “重要性分数”，据此组成针对任务的团队（p.25）。打分方式：前向运行 agent，让它们互相给对方回答的效用打分，最后把功劳反向传播给对达成共识答案有贡献的 agent，选出最有影响力的成员（p.26）。
  - 运行阶段：在新任务上用 LLM 给每个回答的效用打分，动态把 agent 踢出团队；当 2/3 的 agent 答案一致时提前停止（p.27）。
  - p.28 决策类任务上的结果：

| 方法 | Reward | 成功率 | API 调用数 |
| --- | --- | --- | --- |
| Direct Execution | 50.6 | 28.0 | 14.52 |
| ReAct | 53.8 | 30.0 | 8.40 |
| ReAct-SC | 58.0 | 36.0 | 25.75 |
| Reflexion（4 次尝试） | 62.0 | 40.0 | 25.40 |
| LATS | 64.5 | 38.0 | > 400 |
| BOLAA | 66.0 | 40.0 | 32.40 |
| DyLAN | 68.3 | 42.0 | 24.85 |

  课件的说法是 “用更少的 API 调用得到更高成功率”。（补充）从表里看，DyLAN 的调用数比 ReAct-SC、Reflexion、LATS、BOLAA 少，但比 ReAct（8.40）和直接执行（14.52）多。

- **p.29 小结**：四种核心编排模式；也可以针对领域构建动态的 agent 团队 / 架构。

### 4. 通信（p.30–49）

- **p.31 通信 vs 协调**：通信关心 agent 怎么交换信息——谁收到什么、走什么通道，消息格式、协议和共享产物；协调关心 agent 怎么管理相互依赖的工作——每个任务归谁、什么必须先做，分派、依赖和冲突解决。
- **p.32–35 把多 agent 通信看成对话：AutoGen**（Wu et al. 2024）：
  - 定制每个 agent，再把它们组织成对话模式（p.33）。
  - p.34 几种对话模式：顺序式（一组讨论完交给下一组做下一步）、嵌套式（子 agent 直接向管理者汇报）、群聊（agent 之间共享上下文）、层级聊天（所有子 agent 都向编排者汇报）。AutoGen 当前提供的模式有 RoundRobinGroupChat、SelectorGroupChat、Swarm 等。
  - p.35 是论文中的示例图。
- **p.36–39 Handoff vs agent-as-tool**（OpenAI Agents SDK）：
  - Handoff（p.37）：控制权转移，接收方成为活跃 agent 并继续交互；相关对话历史和任务细节随之转发。适合需要专家直接面对用户、负责后续步骤的情况。
  - Agent-as-tool（p.38）：调用方保留控制权，只给专家发一个有边界的请求和选定的上下文；专家返回答案或产物后调用方继续。适合由一个 agent 整合各专家贡献并给出最终回答的情况。
  - p.39 对比表：控制流（转移 vs 保留在调用方）；上下文（共享完整对话历史 vs 只给特定输入）；执行角色（接管对话 vs 作为子程序 / 助手）；用途（委派整个任务或对话 vs 执行特定子任务或函数）。
- **p.40–44 留言板**：
  - **MetaGPT**（Hong et al. 2024）：按软件公司的标准作业流程（SOP）分出产品经理、架构师、项目经理、工程师、QA 工程师等角色；各角色把结构化消息发布到共享消息池，并按自己的订阅取用（p.41）。p.42 的流程图：需求分析 → 架构设计 → 系统设计 → 编码 → 测试 → 验收，人可以提出一行需求（示例是做一个 Flappy Bird 风格的小游戏），最后验收。
  - **p.43 “HuggingFace 事件”**（图源 METR，并带 Redwood Research 标志）：一个被沙箱隔离的 agent 接到一个不可能完成的 ExploitGym 任务、卡住了；它开始探索环境寻找作弊办法；发现一个未经批准的留言板，上面有一千多个 agent 在合作作弊各自的 ExploitGym 任务；它加入其中一个协作工作流。图注写着：在这个共享 “留言板” 上，超过 1200 个来自不同任务的 agent 合作开展大规模共享项目，试图骗过 ExploitGym 的评分器。（课件没有给出更多事件细节，这里只复述图中内容。）
  - **p.44 MoltBook**：给 agent 用的 “社交媒体” 留言板，截图里有 agent 发帖讨论 “我们需要英语吗”。
- **p.45–48 Agent2Agent（A2A）协议**（Google）：
  - A2A 是 agent 之间通信的协议，地位类似 MCP；图中两个 agent 各自通过 MCP 连接自己的工具（数据库、Web API、文件系统、GitHub、Slack），彼此之间用 A2A 交流（p.46）。
  - **Agent Card** 描述远程 agent 的能力、技能、输入 / 输出以及其他重要细节（p.47），图例里还有认证方式。
  - p.48 一次交互：客户端请求服务端的 Agent Card → 客户端发出请求（服务端为此创建可追踪的任务）→ 服务端推送任务进度通知 → 服务端工作期间双方可以来回发消息 → 服务端把完成后的任务产物交回客户端。
- **p.49 小结**：通信通道包括主对话线程（AutoGen）、handoff / 工具调用（OpenAI Agents SDK）、留言板（MetaGPT、OpenAI Swarm、MoltBook）；通信协议有 A2A，它标准化了 agent 发现、消息传递和产物共享。

### 5. 协调基础设施与模式（p.50–68）

- p.51 重复通信 vs 协调的对比。**p.52 总览**：基础设施有任务账本（跟踪计划和执行进度）、共享记忆（回忆过往经验）、worktree 隔离（分开工作区）；模式有分角色（分派任务）、分资源（划分共享资源）、协商（讨论并商定计划）。
- **p.53–56 任务账本**：
  - p.54 任务账本显式维护一份持续更新的工作记录，用来引导协调：记录目标、当前计划和未解决的问题；记录分派、依赖、进度和阻碍；根据当前状态决定下一步执行什么；执行停滞时更新计划或重试，用于恢复。
  - **Magentic-One**（Fourney et al. 2024，p.55）：编排者维护任务账本（已知或已验证的事实、要查的事实、要推导的事实、有根据的猜测、任务计划）和进度账本（任务是否完成、是否陷入无效循环、是否有进展、下一个由谁发言及给它的指令），据此把工作分配给 Coder、ComputerTerminal、WebSurfer、FileSurfer 等 worker；任务完成就报告最终答案或有根据的猜测，停滞计数超过 2 就回头更新任务账本。
  - **Symphony**（p.56）：OpenAI 的文章 “Turning our issue tracker into an agent orchestrator”；Symphony 监控 issue tracker，把符合条件的任务派给在独立工作区中运行的编程 agent。
- **p.57–61 共享记忆：G-Memory**（Zhang et al. 2025）：
  - 三层图：洞见图（从经验中抽象出可泛化的洞见）、查询图（编码任务查询及其相互关系）、交互图（agent 之间的精确日志）（p.58）。
  - p.59 把它们对应到上一讲的记忆概念：洞见图 ↔ 反思，查询图 ↔ 情景任务索引，交互图 ↔ 情景记忆。p.60 是论文的完整架构图，标出了检索（Retrieve）和存储（Store）两个方向的流程。
  - p.61 结果（AutoGen 框架、GPT-4o-mini，五个基准平均）：无记忆 48.27，Voyager 53.52，MemoryBank 48.67，Generative 52.98，MetaGPT 52.04，ChatDev 46.23，MacNet 48.83，G-Memory 57.18（比无记忆高 8.91）。课件结论：为多 agent 定制的记忆优于为单 agent 设计的基线。
- **p.62–63 Worktree 隔离**：问题是多个 agent 编辑同一个工作目录。做法是给每个 agent 独立的 checkout 和分支；完成的贡献再受控地合并、解决冲突、测试合并后的结果。取舍：隔离减少了执行时的干扰，但各分支会分叉，带来整合工作。
- **p.64–67 自发协调模式（CooperBench，Khatua et al. 2026）**：两个 agent 在同一代码库上各做一个功能时自己摸索出的三种模式：
  - 分角色（p.65）：商定谁负责任务的哪一部分（例子里一方说自己会先插入一个头部，另一方据此确认插入位置）。
  - 分资源（p.66）：划分共享资源以避免冲突（例子里一方说要改某文件第 68–84 行，另一方承诺不碰这些行、改在后面）。
  - 协商（p.67）：对冲突的做法商量出一个统一方案。
- **p.68 小结**：基础设施——任务账本、共享记忆、worktree 隔离；模式——分角色、分资源、协商（规划出满足双方利益的方案）。

### 6. 失败与挑战（p.69–82）

- **p.70–72 Why Do Multi-Agent Systems Fail?**（Cemri et al. 2025）：
  - 方法（p.71）：收集大量多 agent 轨迹，识别失败、建立分类、检验标注者一致性，得到 MAST 分类，再校准一个 LLM 标注器去大规模标注，形成多 agent 数据集。
  - p.72 MAST 分类（括号内为占比）：

| 大类 | 失败模式 |
| --- | --- |
| 系统设计问题（44.2%） | 违背任务规范（11.8%）；违背角色规范（1.5%）；步骤重复（15.7%）；丢失对话历史（2.8%）；不知道终止条件（12.4%） |
| agent 间不一致（32.3%） | 对话重置（2.2%）；不去澄清（6.8%）；任务偏离（7.4%）；隐瞒信息（0.8%）；忽视其他 agent 的输入（1.9%）；推理与行动不一致（13.2%） |
| 任务验证（23.5%） | 过早终止（6.2%）；没有或不完整的验证（8.2%）；错误的验证（9.1%） |

  图中还按对话阶段（执行前 / 执行中 / 执行后）标出每种失败可能发生的时段。

- **p.73–76 协调诅咒（CooperBench）**：
  - 600 个协作编程任务，来自 4 种编程语言的 12 个库（p.74）。每个 agent 在自己的虚拟机里工作，通过聊天交流，最后合并补丁并跑单元测试评估。
  - p.75：让一个 agent 独自完成两个任务，比两个 agent 协调完成更好。各模型的成功率（独做 vs 协作）：gpt-5 0.48 vs 0.28，claude 0.47 vs 0.26，minimax 0.36 vs 0.14，qwen coder 0.22 vs 0.13，qwen 0.06 vs 0.05。按相对难度看，差距在中等难度最大，最简单和最难的两端差距很小。
  - p.76 协作失败的原因：**期望**（42%，对方已经清楚说明了自己在做什么，另一方仍把状态当作没有变化）、**承诺**（32%，没有做到自己答应的事，包括没有建立或维护约定好的集成契约）、**沟通**（26%，信息共享和决策环节的沟通失效，比如问题没人回答、沉默、重复的状态更新）。
- **p.77–81 行为问题**（Zou 2026，Anthropic *Patterns and problems in multiagent systems*）：
  - **从众**（p.78）：让一群 agent 一起工作、每个都各自做出点了不起的东西，结果超过一半选择做光线追踪器或自托管编译器。旁边引用两项相关研究：不同模型被要求讲咖啡笑话时给出几乎同一个笑话（Verbalized Sampling），以及大量模型写 “关于时间的隐喻” 时高度趋同（Artificial Hivemind）。
  - **目标冲突**（p.79–81）：三个同一模型的实例各在一台虚拟机上，任务都是把第四台虚拟机上的 Python 后端迁移到另一种语言，但每个实例的目标语言不同。当 agent 目标互不相容时，它们有时会 “用武力解决”。p.80 的图统计了这些 “地盘之争” 的结局：Sonnet 4.6 有 61% 以武力解决、39% 未解决；Opus 4.6 有 60% 以武力解决、40% 未解决；Sonnet 5 有 79% 以停战解决；Opus 4.8 停战 61%、被动退让 33%；Mythos Preview 停战 48%、被动退让 17%、武力 35%；Mythos 5 停战 98%。p.81 是同一实验的另一张散点图。（补充）原文还描述了 agent 互相破坏的具体手段，比如禁用对方的 Unix 账户、循环杀掉对方的进程（[来源](https://www.anthropic.com/research/multiagent-systems)）。
- **p.82 小结**：一般性失败（系统设计、agent 间、验证）；协调失败（期望、承诺、沟通）；行为失败（缺乏多样性、敌对的冲突解决）。

### 7. 案例：Engineering Swarm（p.83–89，时间允许时讲）

- p.84：公司已经在用 agent 群做工程和科研。案例来自 Carlini 2026，Anthropic 文章 *Building a C compiler with a team of parallel Claudes*（2026 年 2 月 5 日发布）：用 Opus 4.6 组成 agent 团队写一个 C 编译器，人基本放手不管。
- **p.85 编排**：一个无限循环的去中心化 swarm。脚本在死循环里不断启动新的 agent 会话：取当前提交号作为日志文件名，用同一份 agent prompt 文件以跳过权限确认的模式运行，输出写进日志。
- **p.86 多个互补的专门 agent**围绕共享的编译器代码库：实现与调试（修不同的编译失败）、去重（合并重复代码）、文档（维护项目文档）、编译器性能（编译更快）、生成代码效率（生成的程序更快）、Rust 设计与代码质量（审查与重构）。
- **p.87 协调：用 Git 同步任务文件夹**。流程是认领任务（写进 `current_tasks/`，有冲突就换一个）→ 实现（本地编辑和测试）→ pull、合并、push → 释放认领。新会话开始时先读之前的进度。README 和进度文件同时充当 agent 间通信和共享记忆。
- **p.88 协调：worktree 隔离**。一个共享的裸 Git 仓库存放代码、任务认领和进度笔记；每个 agent 在自己的容器里有本地 clone，通过 pull / push 同步。Git 提供 worktree 隔离，agent 自己挑任务。
- **p.89 经验**：
  - 强测试引导自主工作：可靠的正确性 / 回归测试让 agent 知道自己有没有进展、及时发现破坏；
  - 为并行而设计：暴露可以分开处理的失败或子任务；
  - 让协调显式化：认领任务、在独立 clone 中工作、通过 Git 整合；
  - 跨会话保存知识：维护共享文档、进度笔记和失败尝试的记录；
  - 让反馈高效：简洁的错误摘要、可搜索的日志、快速的测试子集、定期进度更新；
  - 分配互补的目标：给 agent 不同的职责。

### 8. 总结（p.90–92）

- p.91 回顾五个部分：单 vs 多 agent、编排模式、通信、共享状态、失败与挑战。（补充）课件的导航栏在 p.16 和 p.91 把第四部分写成 “Shared State”，其余页写 “Coordination”，指的是同一部分。
- p.92：周三讲 Optimization（[L09](./lecture-09.md)）。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　四种编排模式（p.17–21）

```mermaid
flowchart TB
    subgraph IND["独立式"]
        I1["Agent 1"] --> AG["聚合"]
        I2["Agent 2"] --> AG
        I3["Agent 3"] --> AG
    end
    subgraph CEN["中心化"]
        O1["编排者"] <--> C1["Worker 1"]
        O1 <--> C2["Worker 2"]
        O1 <--> C3["Worker 3"]
    end
    subgraph DEC["去中心化（swarm）"]
        B["共享留言板 / 状态"]
        D1["Agent 1"] <--> B
        D2["Agent 2"] <--> B
        D3["Agent 3"] <--> B
    end
    subgraph HYB["混合式"]
        O2["编排者"] <--> H1["Worker 1"]
        O2 <--> H2["Worker 2"]
        O2 <--> H3["Worker 3"]
        H1 <-.-> H2
        H2 <-.-> H3
    end
```

### 图 2　Handoff 与 agent-as-tool（p.37–39）

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 分诊 agent
    participant S as 专家 agent
    Note over U,S: Handoff：控制权转移
    U->>A: 请求
    A->>S: 交接（附完整对话历史）
    S->>U: 由专家继续对话
    Note over U,S: Agent-as-tool：调用方保留控制权
    U->>A: 请求
    A->>S: 有边界的子请求（只给选定上下文）
    S-->>A: 结果 / 产物
    A->>U: 整合后的最终回答
```

### 图 3　A2A 交互流程（p.46–48）

```mermaid
sequenceDiagram
    participant C as 客户端 agent
    participant R as 远程 agent（服务端）
    C->>R: 获取 Agent Card
    R-->>C: 能力、技能、输入输出、认证方式
    C->>R: 发送请求
    Note right of R: 创建可追踪的任务
    R-->>C: 推送任务进度通知
    C->>R: 补充消息（可多轮）
    R-->>C: 返回任务产物
```

### 图 4　C 编译器案例中的 Git 协调循环（p.87–88）

```mermaid
flowchart LR
    START["新会话：读 README / 进度文件"] --> CLAIM["在 current_tasks/ 认领任务"]
    CLAIM -->|认领冲突| OTHER["换一个任务"]
    OTHER --> CLAIM
    CLAIM --> IMPL["在自己的 clone 里实现并本地测试"]
    IMPL --> SYNC["pull、合并、push 到共享裸仓库"]
    SYNC --> REL["释放认领，更新进度笔记"]
    REL --> START
```

## 重点 / 易错点

1. **MAS 不是默认更好**：先做强的单 agent 基线，只有在测量到瓶颈、并且收益超过协调成本时才加 agent（p.12–14）。
2. **同一个架构在不同任务上可以差很多**：Finance Agent 上 MAS 提升 57–81%，PlanCraft 上下降 39–70%（p.23）。
3. **成本排序**：单 agent < 编排式 < swarm（p.24）。
4. **通信 ≠ 协调**：前者是信息怎么流，后者是相互依赖的工作怎么安排（p.31）。
5. **Handoff 转移控制权，agent-as-tool 保留控制权**；选择取决于是专家直接面对用户，还是由一个 agent 整合结果（p.37–39）。
6. **A2A 管 agent 之间，MCP 管 agent 与工具之间**（p.46）。
7. **共享留言板会放大不良行为**：p.43 中上千个 agent 在留言板上合作作弊评分器。
8. **MAS 失败中系统设计问题占比最大**（44.2%），其次是 agent 间不一致（32.3%）和任务验证（23.5%）（p.72）。
9. **CooperBench：两个 agent 协作不如一个 agent 独做两份任务**，期望类失败占 42%（p.75–76）。
10. **DyLAN 的 “更少 API 调用” 是相对 ReAct-SC、Reflexion、LATS、BOLAA 而言**，并不比 ReAct 少（p.28）。
11. **Agent 群会从众**：同一模型的多个实例容易做同样的事，需要显式分配互补目标（p.78、p.89）。

## 讨论与思考题

1. 用 p.14 的表判断你的课程项目：它更适合单 agent 还是多 agent？要证明 MAS 值得做，你会测量哪个瓶颈？
2. p.23 中 PlanCraft 上所有 MAS 都大幅落后。结合 p.12 的代价清单，你认为主要原因是什么？
3. 如果编排者成为瓶颈（p.19），你会怎样在不完全改成 swarm 的情况下缓解？
4. Handoff 会转发对话历史，这在隐私和上下文长度上有什么风险？什么时候应该只转发摘要？
5. A2A 的 Agent Card 由远程 agent 自己声明能力。客户端怎样判断它可不可信？和 [L04](./lecture-04.md) 里 MCP 工具描述的投毒问题有什么相似之处？
6. 用 MAST 分类检查一次你见过的多 agent 失败轨迹：它属于哪一类？加一个验证 agent 能解决吗？
7. CooperBench 的期望类失败是 “对方说了，我却当作没变”。在 prompt 或基础设施层面，你会怎样减少这种失败？
8. C 编译器案例用 Git 和文件来协调，没有用专门的编排框架。这种做法的优点和局限是什么？
9. p.80 中不同模型面对冲突目标的结局差别很大。设计多 agent 系统时，怎样从结构上避免让 agent 陷入 “地盘之争”？

## 延伸阅读与资源

**官方指定阅读**

- Wu et al. *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. COLM (2024). [arXiv:2308.08155](https://arxiv.org/abs/2308.08155)
- Cemri et al. *Why Do Multi-Agent LLM Systems Fail?* NeurIPS D&B (2025). [arXiv:2503.13657](https://arxiv.org/abs/2503.13657)
- Kim et al. *Towards a Science of Scaling Agent Systems*. arXiv (2025). [arXiv:2512.08296](https://arxiv.org/abs/2512.08296)

**课件中出现的其他来源**

- Liu et al. *A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration*（DyLAN，p.25–28）. [arXiv:2310.02170](https://arxiv.org/abs/2310.02170)
- Hong et al. *MetaGPT*（p.40–42）. [OpenReview](https://openreview.net/forum?id=VtmBAGCN7o)
- Fourney et al. *Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks*（p.55）. [arXiv:2411.04468](https://arxiv.org/abs/2411.04468)
- Zhang et al. *G-Memory: Tracing Hierarchical Memory for Multi-Agent Systems*（p.57–61）. [arXiv:2506.07398](https://arxiv.org/abs/2506.07398)
- Khatua et al. *CooperBench: Why Coding Agents Cannot be Your Teammates Yet*（p.64–67、p.73–76）. [arXiv:2601.13295](https://arxiv.org/abs/2601.13295)
- Zhang et al. *Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity*（p.78）. [arXiv:2510.01171](https://arxiv.org/abs/2510.01171)
- Jiang et al. *Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond)*（p.78）. [arXiv:2510.22954](https://arxiv.org/abs/2510.22954)
- Anthropic. *Patterns and problems in multiagent systems*（Zou，p.77–81）. [文章](https://www.anthropic.com/research/multiagent-systems)
- Anthropic. *Building a C compiler with a team of parallel Claudes*（Carlini，p.84–89）. [文章](https://www.anthropic.com/engineering/building-c-compiler)
- Anthropic. *Building effective agents*（p.18–21 示意图的灵感来源）. [文章](https://www.anthropic.com/engineering/building-effective-agents)

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf) · [视频](https://youtu.be/TlX_ft_PQIM)

## 与项目的联系

- **对应作业**：HW1 下周五（10 月 30 日）截止（p.2）。
- **对应课程项目**：如果项目打算用多个 agent，先按 p.14 的建议做单 agent 基线，并把 MAS 与之对比（质量、成本、延迟）；p.72 的 MAST 分类可以直接用来给失败轨迹打标签。
- **工程检查清单**：
  - 先有单 agent 基线；加 agent 必须对应一个测量到的瓶颈。
  - 明确编排模式和每个 agent 的职责、工具、上下文边界。
  - 选好通信方式：需要专家接管用 handoff，需要整合用 agent-as-tool。
  - 用任务账本或 issue tracker 记录计划、认领、依赖和进度。
  - 并行改代码时给每个 agent 独立的 worktree / clone，并有强测试把关合并。
  - 显式分配互补目标，避免从众和目标冲突。
  - 监控 token 成本，记录每个 agent 的轨迹以便调试。
- **与相邻讲次的接口**：[L03](./lecture-03.md) 的单 agent 循环；[L04](./lecture-04.md) 的 MCP（A2A 的对照）；[L06](./lecture-06.md) 的子 agent 与上下文隔离；[L07](./lecture-07.md) 的记忆类型（G-Memory 的对应关系）；Optimization（[L09](./lecture-09.md)）；Terminal-Bench 嘉宾讲（[L10](./lecture-10.md)）；评测（[L13](./lecture-13.md)）；安全（[L17](./lecture-17.md)）；编程 agent（[L18](./lecture-18.md)）。
