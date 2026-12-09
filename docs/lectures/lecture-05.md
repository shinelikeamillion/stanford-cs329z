---
title: "L05 Frameworks & Orchestration"
lecture: 5
date: "2026-10-07"
status: complete
theme: "Frameworks & Agent Design"
speakers: "Diyi Yang、Michael Ryan、John Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture05.pdf"
video: "https://youtu.be/q0Q-Hy8TTps"
code: "https://github.com/cs329z/lecture5-frameworks"
tags:
  - frameworks
  - dspy
  - langgraph
  - harness
  - temporal
  - observability
---

# L05 Frameworks & Orchestration

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 132 页，页面上没有印页码；文中的 “p.N” 指 PDF 的页序。课件中大量页面是现场演示的**备用截图**（页脚写着 “This is a backup slide in case we cannot do the live demo”），对应的代码在官方仓库 [cs329z/lecture5-frameworks](https://github.com/cs329z/lecture5-frameworks) 的 `lecture5.ipynb` 里；本页引用代码时以课件截图为准，并对照该笔记本（2026-12-09 拉取的版本）。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：框架之于 agent，就像 PyTorch 之于手写反向传播：它把底层细节藏起来，让你专注在设计上；这一讲按 “模型 → 工作流 → agent” 的控制流光谱，介绍每一层的代表框架：工作流 / 程序层的 DSPy（signature、module、optimizer）和 LangGraph（state、node、edge），agent 层的开源 harness（mini-SWE-agent、OpenHands、Pi、OpenClaw），以及贯穿全局的可靠性（Temporal 持久执行）和可观测性（MLflow、LangSmith、Langfuse），最后给出工程上的最佳实践与局限。

**学习目标（p.6）**：

- 认识 agentic 系统工程中常用的框架；
- 把这些框架引入的抽象，对应回课程里讲过的底层系统设计；
- 评估不同工具在 agent 编排与可靠性上的用处。

**课件的定位（p.5）**：框架把部分底层系统细节抽象掉了。课程其余部分要求你自己实现、理解这些细节；今天的目标是学会这些抽象。

**本讲结构（p.7，课件用同一条导航栏分隔各部分）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 开场 | 通知；PyTorch 类比；学习目标；跟着跑代码 | p.1–8 |
| 什么叫 “工程化” agent | 三根柱子：数据、系统、评测；框架光谱；框架是否真的有人用 | p.9–18 |
| 工作流与程序的框架 | DSPy 的 signature / module / optimizer / agent；LangGraph 的 state / node / edge / agent | p.19–77 |
| 开源 agent harness | harness 的定义与差异；mini-SWE-agent、OpenHands、Pi、OpenClaw；HarnessTax；Meta-Harness | p.78–89 |
| 编排与遥测 | 为什么需要；Temporal 的执行模型与演示；MLflow、LangSmith、Langfuse | p.90–122 |
| 最佳实践与挑战 | 保持简单；让失败可观测、可恢复；Shepherd；做评测；局限 | p.123–132 |

**读完你应该能回答**：

1. AI 系统的三根柱子是什么？“构建 agent” 和 “工程化 agent” 差在哪里？
2. 控制流光谱上，模型、工作流、agent 三层分别由谁决定控制流？各有哪些代表框架？
3. DSPy 的 signature、module、optimizer 分别解决什么问题？GEPA 优化时改的是什么？
4. LangGraph 里 state、node、edge 分别是什么？条件边怎样实现分支？
5. agent harness 由哪些设计选择组成？mini-SWE-agent、OpenHands、Pi、OpenClaw 各做了什么取舍？
6. 为什么同一个模型换个 harness，成功率和成本会差很多？
7. Temporal 里 activity、workflow、worker、server 各负责什么？为什么 workflow 必须是确定性的？
8. 什么时候不该用 agent？为什么不应该只在通用 coding 基准上爬分？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| 三根柱子 | 数据、系统（或模型）、评测 + 指标；三者合起来才是 AI 系统工程 | p.10–12 |
| 控制流光谱 | 从 “模型只是大系统的一小部分” 到 “控制流写在程序里（工作流）” 再到 “控制流交给模型（agent）” | p.14 |
| DSPy signature | 严格定义 LM 的输入和输出（“做什么”） | p.22、p.24–28 |
| DSPy module | 把 signature 和程序逻辑组合成可调用的函数（“怎么做”），如 Predict、ChainOfThought | p.22、p.29–34 |
| DSPy optimizer | 给定数据和指标，改进程序的 prompt 或权重；演示用的是 GEPA | p.22、p.35–44 |
| dspy.ReAct / dspy.RLM | DSPy 内置的 agent 模块：一行定义输入输出和工具；RLM 处理很长的上下文 | p.45–51 |
| LangGraph state | 图共享的工作区，节点读写它；agent 场景下可以就是消息历史 | p.53、p.58 |
| LangGraph node / edge | 节点是读写 state 的函数；边定义控制流，条件边实现分支 | p.55–56、p.66–72 |
| Agent harness | 围绕 LLM 的工具、记忆、上下文管理与执行方式的整体设计 | p.80–81 |
| HarnessTax | 同一个模型换不同 harness，成功率与成本差异明显 | p.86 |
| Meta-Harness | 让 agent 读取过往所有 harness 的代码、轨迹和分数，自动提出新 harness | p.87–88 |
| Temporal | 持久执行框架：activity 可失败可重试，workflow 把 activity 串起来，server 记录执行历史 | p.94–117 |
| 可观测性 | 记录模型调用、工具调用、状态变化和错误，用于调试和监控（MLflow、LangSmith、Langfuse） | p.118–121、p.125 |

## 详细笔记

### 1. 开场（p.1–8）

- p.1 封面：Frameworks & Orchestration，主讲 Diyi Yang、Michael Ryan、John Yang。
- p.2 通知：
  - 项目提案 10 月 9 日（周五）23:59 前在 Gradescope 提交，按组提交，不要每个人各交一份；
  - 本周五前申请 Google 额度（选课学生应已收到 John 的邮件）；Laude 提供的 OpenRouter 额度应该已经可用；
  - HW1 已发布，10 月 30 日（周五）23:59 截止。这是一份新作业，而且相当长，要早点开始。
- p.3–4 类比：问全场谁用过 PyTorch；手写反向传播（自己算梯度、自己更新参数）对比用 PyTorch（`loss.backward()`、`optimizer.step()`）。
- p.5 框架把一些底层系统细节抽象掉了；课程其余部分要求你实现和理解这些细节，今天只学抽象。
- p.8 想跟着跑代码：这份讲义笔记本大约花 1 美元或更少的 OpenRouter 额度。

> ⚠ 不一致：p.8 说跑一遍笔记本 “约 1 美元或更少”，官方代码仓库 README 写的是 “约 1 美分”（2026-12-09 查看）。仓库 README 另外说明 LLM 调用会缓存到磁盘，重复运行几乎不花钱。以仓库为准。

### 2. 什么叫 “工程化” agent（p.9–18）

**2.1 三根柱子（p.10–12）**

| 数据 | 系统或模型 | 评测 + 指标 |
| --- | --- | --- |
| 训练数据、rollout、示范、人类反馈…… | 语言模型、复合 AI 系统 / 工作流、agentic 系统…… | 通过率、精确匹配、LLM 评审、成本 / 延迟…… |

- p.11 只有中间的 “系统” 叫 **AI 系统**；p.12 三者合在一起才叫 **AI 系统工程**。
- p.13 把课程各讲按颜色归类：导论、LLMs for Builders、RAG、工具使用、框架与编排、设计模式、记忆、多 agent、优化属于 “系统或模型”；What Data Do Agents Need? 和数据选择与质量属于 “数据”；评测基础与 LLM-as-Judge 属于 “评测 + 指标”；安全、coding agent、proactive agent 和前沿问题属于 “新兴话题”。

**2.2 框架光谱（p.14–16）**

控制流（agency）光谱从左到右：

| | 模型 | 工作流或复合 AI 系统 | Agent |
| --- | --- | --- | --- |
| 控制流在哪里 | 模型只是大系统中的一小部分 | 逻辑与编排写在程序里 | 控制流由 AI 模型决定 |
| 代表框架 | OpenAI API、Anthropic API、LiteLLM…… | DSPy、LangGraph…… | SWE-agent、OpenHands…… |

- p.15 光谱上方还有两类横跨全局的工具：**可靠性**（Temporal……）和**可观测性**（Langfuse、MLflow……）。
- p.16 本讲三部分的分工：Part 1 讲工作流框架，Part 2 讲 agent harness，Part 3 讲可靠性与可观测性。
- p.17 这些框架真的有人用吗？截图显示 GitHub 星数：dspy 约 38.5k、langgraph 约 42.8k、temporal 约 23.5k；招聘网站上也有大量 DSPy、LangGraph 相关职位（课件截图的数字，随时间会变）。

**2.3 小结（p.18）**

- 工程化 AI 系统需要三个核心部分：数据、系统、评测。
- AI 系统的 agency 光谱：模型 → 工作流 → agent，每一层都有对应的框架。
- 有些框架专门用来提升 agent 的可靠性和可观测性。

### 3. 工作流与程序的框架（p.19–77）

**3.1 DSPy 的三个抽象（p.21–22）**

- **Signature（做什么）**：严格定义 LM 的输入和输出。
- **Module（怎么做）**：把 signature 和程序逻辑组合成可调用的函数。
- **Optimizer**：改进程序的 prompt 或权重，使指标最大化。

**3.2 Signature（p.24–28）**

演示用的场景是一个小日历应用 tinycal：从邮件里抽取事件，写进日历。

- 最简单的是字符串 signature：`"message -> response"`，配 `dspy.Predict` 就能聊天。
- 结构化输出：`"message -> sentiment"`。p.26 指出问题：三条输出分别是 `positive`、`Negative`、`negative`，格式不统一。
- 加类型：`"message: str -> sentiment: Literal['positive','negative','neutral'], confidence: float"`，输出就被约束在三个取值里，并带一个置信度。
- 复杂时用 Signature 类：`ExtractEvent` 的 docstring 是任务说明，输入 `email`，输出 `event_name`、`date`（`dt.date`）、`start`（`dt.time`，注明 24 小时制）、`duration_minutes`，都允许为 `None`。对 “本周五 10 月 9 日上午 10 点 PST 有个会” 抽出 `event_name='meeting'`、`date=2026-10-09`、`start=10:00`、`duration_minutes=None`。
- 可以用 `inspect_history` 看 DSPy 实际发给模型的 prompt（p.27–28 的截图）。

**3.3 Module（p.29–34）**

- 换推理策略只要换模块：`dspy.ChainOfThought(ExtractEvent)` 会先产出推理再给字段。
- 第二个小 signature `PickEmoji`：给事件名挑一个 emoji。
- 自定义模块 `UpdateCalendarFromEmail(dspy.Module)`：在 `forward` 里先调用抽取，再用**普通 Python 控制流**判断邮件里有没有事件（缺事件名、日期或时间就返回 “no event found”），有的话挑 emoji 并调用 `tinycal.add_event`。
- 结果：会议邮件被写进日历；“谢谢你发的幻灯片” 这种邮件返回没有事件。

**3.4 Optimizer（p.35–44）**

问题：**一个小模型能不能做好这个抽取任务？** 让 GEPA 优化器帮我们重写 prompt。

- p.36 先回到三根柱子：优化需要数据和指标。
- **数据（p.37–38）**：50 封带金标的真实风格邮件，打乱后 30 封训练、20 封测试。
- **指标（p.39）**：日期、开始时间、时长**三项全对**记 1 分，否则 0 分；事件名是自由文本，不打分。指标同时返回一段反馈文字（哪一项错了、期望什么、得到什么），GEPA 会把这段反馈给反思模型看。
- **基线（p.40–41）**：大模型（gpt-5.4-nano）在测试集上 20/20 = 100%；小模型 Gemma 3 12B 用同一个 signature 只有 11/20 = **55%**。
- **优化（p.42）**：`dspy.GEPA(metric=..., max_metric_calls=100, reflection_lm=大模型)`，预算 100 次指标调用，约 3 分钟。大模型负责反思小模型的错误，被调的是小模型的 prompt。
- **结果（p.43）**：小模型优化后 20/20 = **100%**（优化前 55%）。
- **改了什么（p.44）**：GEPA 只改了 signature 的说明文字：原来只有一句 docstring（“从邮件中抽取事件信息”），优化后变成一份很长的任务说明，分 “输入格式”（事件名、自然语言日期、时间、时长的各种写法举例，没写时区时按 UTC）、“输出格式”（日期用 ISO 的 YYYY-MM-DD、时间用 HH:MM:SS、时长只有邮件写明时才填整数分钟）和 “抽取规则与易错点” 几部分。

**3.5 DSPy 里的 agent（p.45–51）**

- p.45–47 一行定义 agent：`dspy.ReAct("request -> summary", tools=tinycal.TOOLS)`，请求 “10 月 7 日下午课后和 John 喝 30 分钟咖啡，并给那周每节课加一个书本 emoji”。日历截图里出现了新的咖啡事件，两节课都加了 emoji。
- p.48 `dspy.RLM("inbox, question -> event_names: list[str], dates: list[str]", max_iters=8)`：把 50 封邮件拼成一个长收件箱，问 “哪些活动在 Gates 楼举行、在哪天？”，返回事件名和日期列表。
- p.49 ReAct 回顾（Thought → Act → Obs 循环，图源 ReAct 论文）。p.50 RLM 示意：语言模型在一个环境里用代码查看长上下文，并能递归调用子 LM。

> ⚠ 不一致：p.50 的 RLM 示意图标注的图源是 ReAct 论文（arXiv 2210.03629），应为 Zhang et al. *Recursive Language Models*（[arXiv:2512.24601](https://arxiv.org/abs/2512.24601)，[L02](./lecture-02.md) 也讲过）。

- **DSPy 小结（p.51）**：signature 定义输入输出契约；module 组合并规定如何履行契约（`dspy.Predict`、`dspy.ChainOfThought`、`dspy.BestOfN`……）；optimizer 在给定数据和指标下改进 prompt 或权重；内置 agent 模块 `dspy.ReAct`、`dspy.RLM`。

**3.6 LangGraph 的结构（p.52–58）**

- **State**：图共享的工作区，可以把它看成一个会被图修改的对象（p.53）。
- 每张图都要有 **Start** 和 **End** 节点（p.54）。
- **Node**：读写共享 state 的函数（p.55）。
- **Edge**：定义控制流，有些边是**条件边**（p.56）。
- p.58 LangGraph 里的 agent：state 可以就是消息历史；Start → LLM ⇄ Tools（循环）→ End。

**3.7 LangGraph 演示（p.59–75）**

- **结构化输出（p.61）**：用 Pydantic 定义 `EventDetails`，`llm.with_structured_output(EventDetails)`。
- **State（p.62）**：`class State(TypedDict)`，字段是 `email` 和 `details`。
- **Node（p.63）**：`extract_node(state)` 读 state、算一步、**只返回改动的部分** `{"details": ...}`。
- **Graph（p.64–65）**：`StateGraph(State)` → `add_node` → `add_edge(START, "extract")` → `add_edge("extract", END)` → `compile()`；可以把图画出来，再 `invoke` 一封邮件。
- **条件边与工作流（p.66–72）**：
  - state 扩展出 `emoji`、`status`；
  - 新增 `pick_emoji_node`、`add_to_calendar_node`；
  - 路由函数 `route(state)` 用普通 Python 决定下一步：抽取齐全就去 `pick_emoji`，否则直接 `END`；
  - `add_conditional_edges("extract", route)`，图里画成虚线箭头；
  - 牙医预约邮件被写进日历，“OpenRouter 额度到账了” 这类邮件直接结束。
- **Agent（p.73–75）**：`create_agent(llm, tools=tinycal.TOOLS)` 两行建 agent，图是 LLM ⇄ tools 的循环；请求 “把 10 月 7 日和 John 的咖啡推迟 30 分钟”，日历更新。

- **LangGraph 小结（p.76）**：在图上操作共享 state；节点读写 state；边定义节点之间的控制流；部分边可以是条件边（实现分支工作流）；内置 `create_agent` 建 agent。

**3.8 Part 1 回顾（p.77）**

- 工作流把模型调用、工具和程序逻辑组合成更大的 AI 系统。
- 不同框架暴露不同的抽象：DSPy 用 signature 和 module，LangGraph 用 state、node、edge。
- **控制流由我们设计，也由我们决定模型在哪些地方做决策。**
- 改进需要数据和评测，DSPy 用 optimizer 把这一点显式化。

### 4. 开源 agent harness（p.78–89）

**4.1 什么是 harness（p.80–81）**

- p.80 用 L01 的 agent 结构图：LLM 核心 + 规划与推理 + 记忆 + 工具（检索、计算器、代码、搜索、读写记忆……）+ agent 动作（工具调用、交互、回复用户），与环境（桌面、浏览器、手机 app、游戏、数据库等）之间通过 observe / act 交互。
- p.81 harness 之间的差异：
  - 构建 agent 涉及一系列设计选择：**工具、记忆、上下文管理、执行方式**；
  - 不同 harness 为适应各自的任务和运行环境做不同取舍；
  - 好的 harness 在任务成功率、成本、延迟和用户控制之间取得平衡，合适的平衡取决于用例。

**4.2 四个开源 harness（p.82–85）**

| Harness | 关键设计 |
| --- | --- |
| mini-SWE-agent（p.82） | 除了 bash 没有别的工具；历史完全线性，每一步只是往消息里追加；用 `subprocess.run` 执行动作，每个动作彼此独立（不保留有状态的 shell 会话） |
| OpenHands（p.83） | 每一步存成一个事件（磁盘上一个事件一个 JSON 文件），每步都从事件重建发给模型的消息；用 tmux 保持持久终端，`cd`、环境变量、虚拟环境在命令之间保留；卡住时自我终止：同一个动作和结果重复 4 次就结束运行 |
| Pi（p.84） | 只有四个工具：read、write、edit、bash，系统 prompt 不到 1,000 token；没有权限系统，以启动时的权限运行；历史存成树而不是列表，可以回到更早的消息开分支；刻意保持简单，没有 plan 模式，没有子 agent 工具 |
| OpenClaw（p.85） | 每 30 分钟自己醒来一次：按计划跑一个 heartbeat 回合，不需要说话时回复 `NO_REPLY`；作为一个长期运行的 Gateway 进程，统一管理所有聊天渠道；身份来自 Markdown 文件（AGENTS.md、SOUL.md、IDENTITY.md、USER.md、MEMORY.md），注入系统 prompt；每晚整理记忆：凌晨 3 点后台任务读当天笔记，把值得保留的部分移进 MEMORY.md |

**4.3 Harness 的影响有多大（p.86–88）**

- p.86 Arena 的 HarnessTax：Terminal-Bench 2 上，同一个模型配 Pi、Codex、Claude Code 三种 harness：

| 模型 | Pi（成本 / 成功率） | Codex | Claude Code |
| --- | --- | --- | --- |
| Claude Fable 5 | $1.08 / 71.1% | $0.98 / 72.2% | $1.55 / 75.6% |
| Claude Opus 4.8 | $0.76 / 72.2% | $0.85 / 72.2% | $0.90 / 68.9% |
| Claude Sonnet 4.6 | $0.61 / 65.6% | $0.55 / 63.3% | $0.67 / 62.2% |
| Claude Haiku 4.5 | $0.25 / 47.8% | $0.21 / 31.1% | $0.25 / 41.1% |

  成本指每次 rollout 的花费。没有一个 harness 在所有模型上都最好；模型越弱，harness 的差异越大（Haiku 4.5 上相差 16.7 个百分点）。

- p.87 **Meta-Harness**（Lee et al.）的搜索循环：
  1. agent 读取一个文件系统，里面有所有候选 harness 的源码、执行轨迹和分数，提出一个新 harness；
  2. 在评测任务上评估它；
  3. 把所有日志（代码、推理轨迹、评测分数）存回文件系统的新目录，循环往复。
- p.88 结果：文本分类上，Meta-Harness 超过最好的人工设计 harness（ACE）和现有的文本优化器（TTT-Discover、OpenEvolve），只用 4 次评估就追平了第二名的最终准确率；TerminalBench-2 上，它在 Claude Haiku 4.5 上达到 37.6%，高于所有已报告的人工 harness（Goose 35.5、Terminus-KIRA 33.7、Mini-SWE-Agent 29.8、Terminus-2 28.3、Claude Code 27.5）。

> 补充：p.86 的 Claude Code + Haiku 4.5 是 41.1%（Arena），p.88 的 Claude Code + Haiku 4.5 是 27.5%（Meta-Harness 论文）。两者来自不同来源，测试时间、设置和版本都不同，不能直接对比。

**4.4 小结（p.89）**：构建 agent 没有唯一的方法；课程里你会试验所有这些设计决策；也许你能做出下一个流行的 harness。

### 5. 编排与遥测（p.90–122）

**5.1 为什么需要（p.92–93）**

- p.92 METR 的时间跨度图：不同 LLM 能以 50% 成功率完成的软件任务长度（按人类耗时计）随模型发布时间快速增长。
- p.93：agent 运行时间越来越长（上一页是人类耗时），支撑它们的基础设施必须可靠；日志和可观测性工具有助于调试；这些是好的软件工程实践里得来不易的经验，同样适用于 agent。

**5.2 Temporal 的执行模型（p.94–98）**

- **Activity**：可能失败的功能单元。
- **Workflow**：把 activity 串起来。
- **Server**：有 activity 队列和 workflow 队列（统称 task queue），以及执行历史与状态的存储。
- **Worker**：真正执行 activity 和 workflow 的进程，从队列取任务。

**5.3 演示：持久工作流（p.99–117）**

- **Activity（p.101）**：把前面 DSPy 的抽取和挑 emoji 包成 `@activity.defn` 函数：`extract_event`、`select_emoji`、`add_to_calendar`。
- **Workflow（p.102）**：`CalendarWorkflow` 就是前面 `UpdateCalendarFromEmail.forward` 的翻版，只是每个可能失败的调用都用 `workflow.execute_activity` 包起来，带超时（1 分钟）和重试策略（初始间隔 1 秒，最多 5 次）。笔记本注释强调：**workflow 必须是确定性的**（自己不调用 LLM、不做 I/O），因为 Temporal 会根据记录重放它。
- **Worker（p.103）**：`Worker(client, task_queue="calendar", workflows=[...], activities=[...])`。
- **运行（p.104–106）**：执行两个 workflow，一封有事件、一封没有；每一步都被记录，可以在 Temporal UI 里看到。
- **重试（p.107–111）**：模拟一个不稳定的服务，前两次抛 “503 Service Unavailable”，第三次才成功；server 按 `RetryPolicy` 自动重试，日历最终写入了事件。
- **基于 server 的计时（p.112–117）**：`ReminderWorkflow` 先把事件写进日历（子 workflow），再 `workflow.sleep(seconds)` 到提醒时间，**一行代码就能睡几个月甚至几年**。演示里在睡眠中途杀掉 worker，workflow 仍显示 RUNNING；重新启动一个 worker 后计时器触发、workflow 完成，**前面的 LLM 步骤不会重跑**，因为结果已经记录过（日历里仍只有一个 Lab meeting，没有重复）。

**5.4 其他可观测性框架（p.118–121）**

- MLflow（p.119，可以追踪 DSPy 的调用）、LangSmith（p.120，生产轨迹、延迟、反馈）、Langfuse（p.121，成本、轨迹、评分的仪表盘）。课件只放了截图。

**5.5 小结（p.122）**

- 编排让 agent 保持可靠；可观测性用于调试和监控。
- 软件工程的最佳实践和工具同样适用于 agent 工程。
- **搭好评测、监控、持久执行等，是 “构建 agent” 与 “工程化 agent” 的区别。**

### 6. 最佳实践与挑战（p.123–132）

**6.1 保持简单（p.124）**

- 不一定需要 agent，有时工作流才适合任务。
- 真要建 agent，仔细考虑该给它哪些工具。
- 如果数据很多，甚至可以端到端优化一个模型。

**6.2 让失败可观测、可恢复（p.125）**

- 追踪模型调用、工具调用、状态变化和错误。
- 设置超时、重试上限和执行预算。
- 记录输出、诊断失败；监控系统状态。
- 课件截图里是一段工具报错的日志，并提示：**可以把错误抛回给 agent 让它重试**。

**6.3 例子：Shepherd（p.126）**

- Yu et al. 的 Shepherd：用一个 meta-agent 管理另一个 agent 的执行轨迹，可以观察（observe）、回滚（revert）、分叉（fork）。示例代码里 agent 用 Haiku 实现功能，meta-agent 用 Opus 监督：“测试坏了就回滚 agent 并重试”。
- 三种用法的结果（课件图）：
  - 多 agent 运行时干预：CooperBench 上无 meta-agent 28.8%，加 Sonnet 4.6 作 meta-agent 45.3%，加 Opus 4.7 作 meta-agent 54.7%；
  - 反事实优化：LiveCodeBench 上，未优化 30.7%，GEPA 48.7%，MetaHarness 40.0%，CRO 51.0%；
  - meta-agent 引导的树状 RL：TerminalBench-2 上 Qwen3.5 35B-A3B 从 26.1%（Base）到 34.2%（FlatGRPO）再到 39.4%（Tree-GRPO），Nemotron-3-Super 从 30.3% 到 33.8% 再到 37.2%。

**6.4 做评测（p.127–128）**

- 设计决策最好以评测为依据；评测使优化成为可能；搭一个合适的评测是做 AI 系统最重要的步骤之一。
- 选好指标（准确率、成本、延迟等）；测有代表性的任务、边缘情况和失败场景。
- p.128：**除非你在做通用 coding agent harness 或测试通用的 agent 改进，否则不该在 Terminal-Bench、SWE-bench、DeepSWE 这类标准 coding 基准上爬分**，而应该做你自己领域的评测。

**6.5 局限（p.129）**

- 抽象让你离底层细节更远，所以要清楚底下发生了什么（配图是 “给我看 prompt！” 的梗图，图源 Hamel Husain 的博客）。
- 复杂的 AI 系统很难定位失败出在哪里，**一定要看轨迹**。
- 基于框架开发会增加依赖，依赖外部库的维护。

**6.6 回顾与总结（p.130–132）**

- 工程化 agent 是一个循环：构建 → 运行 → 评测 → 改进。
- 从简单开始，增加的复杂度要有理由。
- 为失败和恢复而设计。
- 用证据和评测衡量质量、成本和延迟。
- 完全理解你的系统是怎么工作的。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　控制流光谱与框架（p.14–16）

```mermaid
flowchart LR
    M["模型<br/>大系统的一小部分<br/>OpenAI / Anthropic API、LiteLLM"] --> W["工作流 / 复合 AI 系统<br/>控制流写在程序里<br/>DSPy、LangGraph"]
    W --> A["Agent<br/>控制流交给模型<br/>SWE-agent、OpenHands"]
    R["可靠性：Temporal"] -.-> W
    R -.-> A
    O["可观测性：Langfuse、MLflow"] -.-> W
    O -.-> A
```

### 图 2　DSPy 的 GEPA 优化流程（p.36–44）

```mermaid
flowchart LR
    D[("50 封带金标邮件<br/>30 训练 / 20 测试")] --> G["GEPA<br/>预算 100 次指标调用"]
    S["小模型 + signature<br/>（只有 docstring）"] --> G
    MT["指标：日期、时间、时长全对 = 1<br/>并返回文字反馈"] --> G
    RL["反思模型（大模型）"] --> G
    G --> S2["改写后的长说明文字"]
    S2 --> E["测试集：55% → 100%"]
```

### 图 3　LangGraph 的条件边工作流（p.66–72）

```mermaid
flowchart LR
    ST(["START"]) --> EX["extract<br/>结构化抽取"]
    EX -. "事件名、日期、时间齐全" .-> PE["pick_emoji"]
    EX -. "否则" .-> EN(["END"])
    PE --> AC["add_to_calendar"]
    AC --> EN
```

### 图 4　Temporal 的执行模型（p.95–98、p.112–117）

```mermaid
flowchart LR
    C["你的代码（client）<br/>启动 workflow"] --> Q["server：task queue<br/>activity 队列 / workflow 队列"]
    Q --> WW["workflow worker<br/>确定性编排"]
    Q --> AW["activity worker<br/>LLM 调用、写日历<br/>失败按 RetryPolicy 重试"]
    WW --> H[("执行历史与状态")]
    AW --> H
    H -. "worker 挂掉后重放<br/>已完成的步骤不重跑" .-> WW
```

### 图 5　工程化 agent 的循环（p.130）

```mermaid
flowchart LR
    B["构建<br/>从简单开始"] --> R["运行<br/>超时、重试、预算、追踪"]
    R --> E["评测<br/>领域评测、成本、延迟"]
    E --> I["改进<br/>看轨迹、优化 prompt / 权重 / harness"]
    I --> B
```

## 重点 / 易错点

1. **框架是抽象，不是替代理解**：课程要求你自己实现底层（HW1 明确不许用现成 agent 框架，见[课程大纲](../syllabus.md)），这一讲只是认识这些抽象（p.5）。
2. **光谱的关键是 “控制流由谁决定”**：工作流的控制流写在程序里，agent 的控制流交给模型（p.14）。
3. **DSPy 的 signature 是契约**：类型能直接消除格式不一致（p.26 的 positive / Negative / negative）。
4. **GEPA 改的是说明文字**，不是模型权重；它用大模型反思小模型的错误，靠的是指标返回的文字反馈（p.39、p.42–44）。
5. **LangGraph 节点只返回改动的那部分 state**（p.63），条件边用普通 Python 函数做路由（p.69）。
6. **harness 的设计差异很具体**：工具数量、历史是线性还是树、shell 是否有状态、是否有权限系统、何时自我终止（p.82–85）。
7. **同一个模型，harness 不同结果不同**：没有一个 harness 在所有模型上都最好，弱模型上差异更大（p.86）。
8. **Temporal 的 workflow 必须确定性**：LLM 调用和 I/O 都放在 activity 里；重放时已完成的 activity 不重跑（p.102、p.117）。
9. **先问要不要 agent**：工作流能解决就用工作流（p.124）。
10. **不要在通用 coding 基准上爬分**，除非你做的就是通用 coding agent；要做自己领域的评测（p.128）。
11. **看轨迹**：复杂系统的失败点很难定位，可观测性是前提（p.125、p.129）。

## 讨论与思考题

1. 你的课程项目处在光谱的哪一段？如果改成工作流或者改成 agent，会得到什么、失去什么？
2. DSPy 的 signature 与 [L04](./lecture-04.md) 的 function calling JSON Schema 有什么相似和不同？
3. GEPA 只改说明文字就让小模型从 55% 到 100%。这说明了什么？这个结果在多大程度上依赖 20 封测试邮件这个规模？
4. 如果 GEPA 的指标只返回 0/1、不返回文字反馈，你觉得优化效果会怎样？为什么？
5. LangGraph 的条件边和让 LLM 自己决定下一步（agent）相比，在可靠性和灵活性上各有什么取舍？
6. OpenHands 的 “重复 4 次就停” 和 mini-SWE-agent 的线性历史，各自在防范什么问题？你在 HW1 里会怎样实现停止条件？
7. Pi 没有权限系统，OpenClaw 会定时自己醒来。这两种设计各有什么安全风险？
8. p.86 中 Haiku 4.5 在三种 harness 上相差 16.7 个百分点。如果你要发表一个 “模型 A 比模型 B 好” 的结论，应该怎样控制 harness？
9. 在 Temporal 里，为什么 LLM 调用应该放在 activity 而不是 workflow 里？如果放错了会发生什么？
10. 为你的项目列出三条需要追踪的轨迹字段，以及三个需要设置的上限（超时、重试、预算）。

## 延伸阅读与资源

**官方指定阅读**

- Khattab et al. *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines*. ICLR (2024). [arXiv:2310.03714](https://arxiv.org/abs/2310.03714)
- LangChain. *LangGraph Overview*. [文档](https://docs.langchain.com/oss/python/langgraph/overview)
- Arena.ai. *HarnessTax: How Much Does the Harness Matter for Coding Agents?* (2026). [博客](https://arena.ai/blog/coding-agents-harness-tax)

**课件中出现的论文与项目**

- Yao et al. *ReAct: Synergizing Reasoning and Acting in Language Models*（p.49）. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Zhang et al. *Recursive Language Models*（p.50）. [arXiv:2512.24601](https://arxiv.org/abs/2512.24601)
- Agrawal et al. *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning*（p.42 演示用的优化器，详见 [L09](./lecture-09.md)）. [arXiv:2507.19457](https://arxiv.org/abs/2507.19457)
- Lee et al. *Meta-Harness: End-to-End Optimization of Model Harnesses*（p.87–88）. [arXiv:2603.28052](https://arxiv.org/abs/2603.28052)
- Yu et al. *Shepherd: Enabling Programmable Meta-Agents via Reversible Agentic Execution Traces*（p.126）. [arXiv:2605.10913](https://arxiv.org/abs/2605.10913)
- METR. *Time horizons*（p.92）. [页面](https://metr.org/time-horizons/)
- Hamel Husain. *Fuck You, Show Me The Prompt*（p.129 图源）. [博客](https://hamel.dev/blog/posts/prompt/)
- 开源 harness：mini-SWE-agent、OpenHands、Pi、OpenClaw（p.82–85）；编排与可观测性：[Temporal](https://temporal.io/)、[MLflow](https://mlflow.org/)、[LangSmith](https://www.langchain.com/langsmith)、[Langfuse](https://langfuse.com/)（p.94–121）

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf) · [视频](https://youtu.be/q0Q-Hy8TTps) · [代码仓库](https://github.com/cs329z/lecture5-frameworks)

## 与项目的联系

- **对应作业**：HW1 10 月 30 日截止（p.2）。HW1 要求不用现成 agent 框架从零搭 harness（见[课程大纲](../syllabus.md)），所以本讲的价值在于看清框架帮你做了哪些事：工具 schema、历史管理、停止条件、重试，这些都要自己写。p.82–85 四个 harness 的设计取舍可以直接拿来对照。
- **对应课程项目**：提案 10 月 9 日截止（p.2）。p.128 提醒：项目应该在自己的领域评测上衡量，而不是去爬通用 coding 基准。
- **工程检查清单**：
  - 先判断用工作流还是 agent（p.124），控制流能写死的地方就写死。
  - LM 调用的输入输出用带类型的契约（signature / Pydantic / JSON Schema）约束。
  - 有数据和指标时考虑自动优化 prompt；指标最好能返回可读的错误反馈。
  - harness 的设计选择逐项写下来：工具集、历史结构、shell 是否有状态、权限、停止条件。
  - 长任务把可能失败的步骤（LLM 调用、外部 API）隔离出来，加超时、重试和预算；需要时用持久执行。
  - 记录完整轨迹（模型调用、工具调用、状态变化、错误），失败时先看轨迹。
  - 比较模型或方法时固定 harness，并同时报告成本。
- **与相邻讲次的接口**：[L01](./lecture-01.md) 的 agent 结构与工作流 vs agent；[L02](./lecture-02.md) 的 RLM 与上下文工程；[L04](./lecture-04.md) 的工具调用；设计模式与脚手架（[L06](./lecture-06.md)）；记忆（[L07](./lecture-07.md)，OpenClaw 的 MEMORY.md）；优化（[L09](./lecture-09.md)，GEPA）；Terminal-Bench（[L10](./lecture-10.md)）；评测（[L13](./lecture-13.md)、[L15](./lecture-15.md)）。
