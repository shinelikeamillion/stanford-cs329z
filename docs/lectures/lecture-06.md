---
title: "L06 Agent Design Patterns & Scaffolds"
lecture: 6
date: "2026-10-12"
status: complete
theme: "Frameworks & Agent Design"
speakers: "Diyi Yang、Michael Ryan、John Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture06.pdf"
video: "https://youtu.be/JC_pLC5EX_w"
tags:
  - design-patterns
  - workflows
  - react
  - reflexion
  - codeact
  - context
---

# L06 Agent Design Patterns & Scaffolds

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 86 页，页面上没有印页码；文中的 “p.N” 指 PDF 的页序。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：设计模式是 “半成品”，要自己补完、改到适合自己的环境（Martin Fowler，p.4）；这一讲先回顾工作流与 agent 的区别，然后讲三组模式：**工作流模式**（Anthropic 的五种：prompt chaining、routing、parallelization、orchestrator-workers、evaluator-optimizer，以及 STORM、Archon 这样的组合），**推理 / 行动模式**（ReAct、Reflexion、CRITIC、CodeAct、ReWOO、LLMCompiler），**上下文管理模式**（事件日志、记忆卸载、压缩、观察遮蔽、上下文隔离），最后用 Pi 这个极简 harness 做案例。

**学习目标（p.6）**：

- 定义工作流和 agent 的常见设计模式；
- 比较不同的 agent 上下文管理模式；
- 分析一个生产级 agent harness（例如 Pi）里的设计决策。

**本讲结构（p.7，课件用同一条导航栏分隔各部分）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 开场 | 通知；设计模式的含义；学习目标 | p.1–7 |
| 回顾：工作流 vs agent | 控制流在哪里；可预测性 vs agency；对比表 | p.8–12 |
| 工作流设计模式 | Anthropic 五种模式；组合：STORM、Archon | p.13–30 |
| Agent 模式：推理 / 行动 | ReAct、Reflexion、自我纠错的局限、CRITIC、CodeAct、ReWOO、LLMCompiler | p.31–54 |
| Agent 模式：上下文 | 上下文工程两原则；五种上下文管理模式；LangChain 的分类 | p.55–75 |
| 案例：Pi | 设计理念、工具、循环、上下文管理、安全 | p.76–83 |
| 总结 | 回顾；预告下次讲记忆 | p.84–86 |

**读完你应该能回答**：

1. 工作流和 agent 的控制流分别在哪里？各适合什么任务？
2. Anthropic 的五种工作流模式分别是什么、各自适合什么场景？evaluator-optimizer 成立需要哪两个条件？
3. STORM 用到了哪些工作流模式？
4. ReAct、Reflexion、CodeAct、ReWOO / LLMCompiler 各自的关键洞见是什么？
5. 为什么 “让 LLM 评判自己的答案” 可能反而变差？Reflexion 和 CRITIC 怎样绕开这个问题？
6. 上下文工程的两条原则是什么？五种上下文管理模式各解决什么问题？
7. 观察遮蔽和 LLM 摘要相比，成本和效果如何？
8. Pi 刻意不做哪些功能？它用了哪些上下文管理方式？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| 工作流 vs agent | 控制流在代码里（固定分支、路由、循环）vs 在 LLM 的决策里（根据观察选下一步） | p.9–12 |
| Prompt chaining | 把大任务拆成一串小步骤，用延迟换准确率 | p.16 |
| Routing | 先分类输入，再交给合适的 LLM（模型或 prompt 不同），也可用来省钱 | p.17 |
| Parallelization | 分段（sectioning，独立子任务并行）或投票（voting，同一输入跑多次再汇总） | p.18 |
| Orchestrator-workers | 一个 LLM 动态拆分任务、派给 worker LLM；子任务是动态生成的 | p.19 |
| Evaluator-optimizer | 一个 LLM 生成，另一个评估并给反馈，循环迭代 | p.20 |
| STORM / Archon | 组合工作流模式的例子：写维基式文章；推理时技术的架构搜索 | p.22–29 |
| ReAct | 行动之前先推理：Thought → Action → Observation 循环 | p.33–36 |
| Reflexion | 把评估和自我反思写成 “记忆”（上下文），供下一次尝试使用 | p.37–40 |
| CRITIC | 给验证器加外部工具，做成 agentic 验证器 | p.42 |
| CodeAct | 用可执行代码而不是 JSON 作为动作的形式 | p.43–46 |
| ReWOO / LLMCompiler | 先规划再执行，把 agent 的执行变回工作流；LLMCompiler 加上并行执行与动态重规划 | p.47–52 |
| 上下文工程两原则 | 聚焦上下文（只留当前任务需要的）；保持连续性（保留需求、目标、约束、进度，也意味着保住 KV cache） | p.59 |
| 持久事件日志 | 不可变的事件记录，每次调用 LLM 时从日志重建输入（OpenHands） | p.62–63 |
| 记忆卸载 | 把知识存进记忆或文件，以便裁剪上下文（MemGPT） | p.64 |
| Compaction | 让 LLM 把之前的推理、动作、观察总结成更短的描述 | p.65 |
| 观察遮蔽 | 不做摘要，直接截断或隐藏旧的工具输出 | p.66–68 |
| 上下文隔离 / 渐进披露 | 用子 agent 做具体任务；工具和上下文需要时再披露（如 skill 文件） | p.69–70 |

## 详细笔记

### 1. 开场（p.1–7）

- p.1 封面：Agent Design Patterns and Scaffolds，主讲 Diyi Yang、Michael Ryan、John Yang。
- p.2 通知：
  - Google 额度申请尽快提交（详见 Ed）；
  - 注意 ICLR 投稿格式：提案阶段基本宽松，期中和期末报告会严格执行；
  - HW1 10 月 30 日（周五）截止；
  - 期中 demo 11 月 4 日截止，报告 11 月 6 日截止。
- p.3 以经典的《设计模式》（GoF）一书和单例模式为例引出 “设计模式” 的概念。
- p.4 Martin Fowler：模式是 “半成品”，总要你自己补完，并改到适合你的环境。
- p.5：构建 agent 系统要做很多设计决策；今天介绍设计模式，实践中你会定制自己的方案。

> ⚠ 不一致：p.2 写期中 demo 11 月 4 日截止；官方日程（2026-12-09 查看）的 Deadlines 表写的是 Midpoint Demo Video 与 Midway Report 都在 11 月 6 日截止。以官网为准。

### 2. 回顾：工作流 vs agent（p.8–12）

- p.9 控制流光谱（与 L05 相同），并举例：
  - 模型：GPT-6 Sol、Claude Fable 5.1；
  - 工作流 / 复合 AI 系统：邮件分类器、新闻摘要器；
  - agent：客服 agent、coding agent。
- p.10（图源 LangChain 博客）：工作流的控制流在程序逻辑里，所以**更可预测**；agent 的控制流在 LLM 的决策里，所以**更灵活、更能适应**。图里可预测性随 agency 增加而下降。
- p.11 用 L05 的两张 LangGraph 图对比：工作流是 extract → pick_emoji → add_to_calendar 的固定流程；agent 是 model ⇄ tools 的循环。
- p.12 对比表：

| | 工作流 | Agent |
| --- | --- | --- |
| 控制流 | 代码 | LLM |
| 适应方式 | 固定（写死的）分支、路由、循环 | 根据观察选择下一步 |
| 最适合 | 结构清晰、可重复的任务 | 需要探索和灵活决策的任务 |
| 例子 | 工单分类 → 检索政策 → 起草自动回复 | 用工具调查并解决工单问题 |

  真实系统常常把工作流和 agent 结合起来用。

### 3. 工作流设计模式（p.13–30）

**3.1 Anthropic 的五种模式（p.14–20）**

来源是 Anthropic 的 *Building Effective Agents*（p.14）。

| 模式 | 做法 | 适用 / 注意 | 课件页 |
| --- | --- | --- | --- |
| Prompt chaining | 把大任务拆成一串小步骤 | 用延迟换准确率；任务复杂、能从拆分中获益时有用 | p.16 |
| Routing | 对输入分类，交给合适的 LLM（模型或 prompt 可以不同） | 任务有几类、每类处理方式不同；也能省钱省时（简单的交给弱模型） | p.17 |
| Parallelization | **分段**：把独立的工作并行处理（例如一边判断查询是否安全，一边处理查询）；**投票**：同一输入处理多次，由聚合器下结论（推理时扩展） | 让每次调用只关注一个方面 | p.18 |
| Orchestrator-workers | 一个 LLM 动态拆分任务，派给 worker LLM | 难以预知需要哪些、多少子任务时；与并行化相似，但子任务是动态生成的 | p.19 |
| Evaluator-optimizer | 一个 LLM 生成，另一个评估并给反馈，循环 | 两个必要条件：(1) 反馈清晰、说得出来；(2) LLM 有能力给出这种反馈。还要求生成器能根据反馈改进 | p.20 |

**3.2 组合：STORM（p.21–25）**

- p.21：真实系统是这些基本模式的组合。
- p.22 STORM 的用法：输入一个主题（例如 2024 年花莲地震），生成一篇带大纲和引用的维基式长文。
- p.23 流程（Shao et al.）：
  1. 调研：找相关文章；
  2. 识别视角：确定从哪些角度提问；
  3. 维基写手（带某个视角）提问；
  4. 专家拆分查询、搜索与筛选、综合回答（加入可信来源）；
  5. 多轮对话汇集成对话记录与参考资料；
  6. 先直接生成一个草稿大纲，再用对话内容精修成最终大纲。
- p.24 课件把各部分对应到模式：整体流程是 **prompt chaining**；多个视角的对话是 **orchestrator-workers**（课件注明这里更接近并行化）；写手与专家的问答循环大致是 **evaluator-optimizer**；多路对话汇总是 **parallelization**。
- p.25 结果（与人写文章对比 + 1–5 分的评分标准）：

| 方法 | ROUGE-1 | ROUGE-L | 实体召回 | 趣味性 | 组织 | 相关性 | 覆盖 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Direct Gen | 25.62 | 12.63 | 5.08 | 2.87 | 4.60 | 3.10 | 4.16 |
| RAG | 28.52 | 13.18 | 7.57 | 3.14 | 4.22 | 3.05 | 4.08 |
| oRAG | 44.26 | 16.51 | 12.57 | 3.90 | 4.79 | 4.09 | 4.70 |
| **STORM** | **45.82** | **16.70** | **14.10** | **3.99** | 4.82 | **4.45** | **4.88** |
| 去掉大纲阶段 | 26.77 | 12.77 | 7.39 | 3.33 | **4.87** | 3.35 | 4.37 |

  去掉大纲阶段后大多数指标大幅下降，说明 “先写大纲” 这一步（prompt chaining 的一环）很关键。

**3.3 组合：Archon（p.26–29）**

- p.26 Archon（Saad-Falcon et al.）：一个推理时技术的架构搜索框架。输入是目标基准、推理调用预算、可用的 LLM 和推理时技术；用贝叶斯优化在这些技术的组合空间里搜索，输出最优的 Archon 架构。
- p.27 推理时技术一览：

| 技术 | 作用 | 推理成本 | 适用领域 |
| --- | --- | --- | --- |
| Generator | 根据指令生成候选回答 | 每个候选 1 次 | 全部 |
| Fuser | 把多个候选合成一个 | 每个输出 1 次 | 全部 |
| Critic | 给每个候选列出优缺点 | 1 次 | 全部 |
| Ranker | 返回 top-K 候选 | 1 次 | 全部 |
| Verifier | 返回推理经过验证的候选 | 每个候选 2 次 | 推理任务 |
| Unit Test Generator | 生成单元测试来评估候选 | 1 次 | 推理任务 |
| Unit Test Evaluator | 用生成的测试给候选打分 | 每个候选 1 次 | 推理任务 |

- p.28 搜出来的数学（MATH）架构示例：多个 generator（每个采样 5 次）→ critic → ranker → 多层 fuser → verifier → 输出。
- p.29 在 ArenaHard、AlpacaEval、MATH、CodeContests 的平均成绩上，Archon 的分数随输入 / 输出 token 预算增加而持续上升，超过 AFlow、ADAS、MoA 等方法，以及 o1 的水平线。

**3.4 小结（p.30）**：工作流比 agent 更容易复现和调试；五种常见模式；真实工作流往往是这些部件更大的组合。

### 4. Agent 模式：推理与行动（p.31–54）

- p.32：除了工具本身，还要设计 LLM **怎样推理、怎样与环境交互**。

**4.1 ReAct（p.33–36）**

- 关键洞见：**行动之前先推理**（p.33）。
- p.34 HotpotQA 例子（ReAct 论文图 1）：直接回答、只推理（CoT）、只行动（Act-only）都答错了，ReAct 交替思考和搜索，最终答对。
- p.35 有趣的是，原论文发现要**微调**才能获得最好表现（PaLM 8B / 62B / 540B 上，微调后的 ReAct 明显好于 prompting）；如今把模型微调成 agent 已是后训练的常规做法。
- p.36 PaLM-540B prompting：HotpotQA（EM）Act 25.7、ReAct 27.4；Fever（准确率）Act 58.9、ReAct 60.9。行动前先推理有用，“先写想法再行动” 今天仍然很常见。

**4.2 Reflexion 与自我纠错（p.37–42）**

- 关键洞见：**自我反思有用**（p.37）。
- p.38 算法：actor 生成轨迹 → evaluator 评估 → self-reflection 模型把评估变成文字反思 → 存进长期记忆 → 下一次尝试时作为上下文。**把评估 / 反思变成 actor 的 “记忆”（上下文）。**
- p.39 在决策（ALFWorld）、编程、推理三类任务上的示例轨迹。
- p.40 HotPotQA 上，加 Reflexion 后成功率随尝试次数上升；对照实验显示，**起作用的是 LLM 的反思，而不只是把过去的轨迹放进去**（只给过去轨迹的 EPM 提升有限）。
- p.41 **自我纠错的局限**（Huang et al., *Large Language Models Cannot Self-Correct Reasoning Yet*）：
  - 让 LLM 评估自己的回答会**降低**表现。例如 GPT-4-Turbo 在 GSM8K 上标准 prompting 91.5、CommonSenseQA 84.0；用三种不同的反馈 prompt 自我纠错一到两轮后，GSM8K 为 88.0–91.0，CommonSenseQA 为 74.5–83.5，都没有超过不纠错的结果。
  - Reflexion 绕开这个问题的办法是用**外部环境反馈**。
  - 这个发现早于推理模型；推理模型在推理过程中表现出很强的自我纠错能力。今天的自我反思通常内置在 LLM 的推理里，而不是显式地强加。
- p.42 **CRITIC**：给验证器加上外部工具（知识库、代码解释器、文本 API、计算器、搜索引擎），做成 agentic 验证器。AmbigNQ 上 CRITIC 随迭代提升，去掉工具的版本几乎不涨。

> ⚠ 不一致：p.42 的表格出处写的是 arXiv 2310.01798（这是 p.41 Huang et al. 那篇）。CRITIC 本身是 Gou et al. *CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing*（[arXiv:2305.11738](https://arxiv.org/abs/2305.11738)，ICLR 2024）。

**4.3 CodeAct（p.43–46）**

- 关键洞见：**代码是动作的合适形式**（p.43）。
- p.44–45 同一个任务：在美国、日本、德国、印度中找出购买某款手机最划算的国家。
  - JSON 动作：每次只能调一个工具（查价格、查运费、查汇率……），要好多轮；
  - 代码动作：一段 Python 用循环和变量把所有国家一次算完，还能直接用 Python 库，最后得出日本 904.0。
- p.46 在多个模型上，代码作为动作的成功率更高，平均交互轮数更少。

**4.4 先规划再执行：ReWOO 与 LLMCompiler（p.47–52）**

- 关键洞见：**规划让 agent 的执行重新变回工作流**（p.47）。
- p.48 ReWOO（Reasoning WithOut Observation）：planner 一次性写出带变量（#E1、#E2……）的完整计划，worker 依次执行工具调用填变量，solver 最后综合作答；中间不需要每步都把观察送回 LLM。
- p.49 在准确率–token 消耗图上，ReWOO 比 ReAct 用更少 token 达到更高准确率。
- p.50 LLMCompiler 与 ReWOO 的区别：**并行执行**和**动态重规划**。结构是函数调用规划器（生成任务的 DAG）→ 任务获取单元（按依赖分发）→ 执行器（并行调用工具）。
- p.51 例子：“Scott Derrickson 和 Ed Wood 是同一国籍吗？” ReAct 顺序搜两次，LLMCompiler 并行搜两人，延迟加速 1.8 倍。
- p.52 结果（GPT 闭源模型）：

| 基准 | ReAct 准确率 | LLMCompiler 准确率 | LLMCompiler 加速 |
| --- | --- | --- | --- |
| HotpotQA | 61.52 | 62.00 | 1.80× |
| Movie Rec. | 68.60 | 77.13 | 3.74× |
| ParallelQA | 89.09 | 89.38 | 2.15× |
| Game of 24（对比 Tree-of-Thoughts 74.00） | — | 75.33 | 2.89× |

  加速是相对于 ReAct（Game of 24 相对于 Tree-of-Thoughts）的延迟；OpenAI 的并行函数调用在 HotpotQA、Movie Rec.、ParallelQA 上分别加速 1.61×、2.76×、1.86×。LLaMA-2 70B 上 LLMCompiler 也有 1.40×–2.82× 的加速。

**4.5 小结（p.54）**

- ReAct：行动前推理有用。
- Reflexion：自我反思今天已融入推理过程。
- CodeAct：代码是很好的动作形式。
- ReWOO / LLMCompiler：今天 “编译工作流” 主要通过并行工具调用实现，但规划仍然重要。
- 有时工作流仍用于 “子 agent” 的编排。

### 5. Agent 模式：上下文管理（p.55–75）

**5.1 为什么要管上下文（p.56–59）**

- p.56 agent 结构里加一个**上下文管理器**：在人、LLM 调用、环境之间决定每次调用看到什么。
- p.57 Anthropic 的 prompt engineering vs context engineering 对比图：前者是给单次查询写好 prompt；后者是在多轮中，从系统 prompt、工具、记忆文件、消息历史等可能的内容里**挑出每一轮要放进上下文的部分**。
- p.58 回顾 Claude 2.1 的大海捞针热力图：长上下文中间的信息容易丢。
- p.59 **两条原则**：

| 聚焦上下文 | 保持连续性 |
| --- | --- |
| 上下文窗口里只留当前任务需要的；完整历史不必都在上下文里；信息过多就是上下文膨胀 | 操作上下文时要保住需求、目标、约束、进度等；实践中这也意味着要**保住 KV cache** |

**5.2 五种模式（p.60–71）**

| 模式 | 做法 | 例子 | 课件页 |
| --- | --- | --- | --- |
| 持久事件日志 | 从系统事件重建上下文 | OpenHands | p.62–63 |
| 记忆卸载 | 把知识存到记忆，从而可以裁剪上下文 | MemGPT | p.64 |
| Compaction | 把之前的上下文总结成压缩描述 | — | p.65 |
| 观察遮蔽 | 隐藏或截断旧的工具输出 | Lindenbauer et al. | p.66–68 |
| 上下文隔离 | 用子 agent 做具体任务，上下文里只放手头任务真正需要的 | LangChain、Anthropic skills | p.69–70 |

- **持久事件日志（p.62–63）**：OpenHands 把所有动作和观察存成事件流。
  - 一切都按发生时的样子保存，即使 LLM 的输入需要改动；事件日志可以是不可变的（只追加）。
  - 每次调用 LLM 时，从事件日志重建输入。
  - 事件日志还方便外部观察者挂钩子监控系统状态。
- **记忆卸载（p.64）**：MemGPT 的例子：用户说 “我男朋友 James 给我烤了生日蛋糕”，agent 用 `working_context.append` 把 “生日在二月”“男朋友叫 James” 写进记忆；几天后用户问起，agent 用 `recall_storage.search` 找回。把东西存进记忆或文件，就能裁掉上下文中的相应部分。
- **Compaction（p.65）**：让 LLM 总结之前的推理、动作、观察，把历史压缩成更少的 token；让压缩本身也是 agentic 的会更有帮助。
- **观察遮蔽（p.66–68）**：
  - p.66 一个未做处理的 agent 的 token 构成：观察约占 83.9%，推理 9.6%，动作 6.5%；
  - p.67 不用 LLM 把上下文压成摘要，而是把旧的观察直接截断；对 coding agent 尤其有用，因为观察可能很长；
  - p.68 三个模型上的 “解决率 vs 每题成本”（数值是我从散点图上估读的）：两种方法的成本都约为原始 agent 的一半。Gemini 2.5 Flash 和 Qwen3-Coder 480B 上，两种方法的解决率与原始 agent 相当或略高（Qwen3-Coder 上原始 agent 每题约 1.3 美元，两种方法约 0.6 美元，解决率都在 50% 以上）；但 Gemini 2.5 Flash（Thinking）上，两种方法的解决率低于原始 agent（约 36% 与 31%，原始约 40%），观察遮蔽仍好于 LLM 摘要。
- **上下文隔离（p.69–70）**：
  - p.69 规划后把子任务分给多个 agent，各自在隔离的上下文窗口里并行计算；
  - p.70 **渐进披露**：不必把所有工具和上下文都放进初始 prompt，可以需要时再披露，例如 skill 文件（SKILL.md 的 YAML 头只放名字和描述，正文需要时再读）。
- p.71 **这些策略都兼容**：可以先把知识卸载到记忆再压缩上下文；可以既用事件日志构建上下文，又截断观察。真实系统是多种或全部策略的组合。

**5.3 LangChain 的分类（p.73–74）**

- 四类操作：**写**上下文（跨会话的长期记忆、会话内的草稿本、状态）；**选**上下文（取工具、从草稿本取、取长期记忆、取相关知识）；**压缩**上下文（总结以保留相关 token、裁剪以删掉无关 token）；**隔离**上下文（在 state 里分区、放进环境 / 沙箱、分给多个 agent）。
- p.74 预告：长期记忆、检索记忆等在周三（[L07](./lecture-07.md) 记忆）讲，“分给多个 agent” 在下周一（[L08](./lecture-08.md) 多 agent）讲。

**5.4 小结（p.75）**：事件日志、记忆、压缩、观察遮蔽、上下文隔离是上下文管理的几种关键模式；真实系统把它们组合使用；上下文工程由两条核心原则驱动：保持上下文聚焦、保持连续性。

### 6. 案例：Pi（p.76–83）

- p.78 **设计理念**：“Pi 是一个极简 agent harness。让 Pi 适应你的工作流，而不是反过来。” Pi 非常基础，社区在它之上做了大量扩展，补上其他主流 harness 的功能。Pi 缺少的东西：没有子 agent、没有权限检查、没有 plan 模式、没有 agent 待办列表、没有后台 bash。
- p.79 **工具**：默认只启用 read、bash、edit、write；尽量减少工具膨胀；其他工具（grep、find、ls 等）都是 bash 的子集。
- p.80 **循环**：ReAct 风格，先推理再执行 JSON 工具调用；上下文建成一棵树，可以回到之前的分支继续另一条对话线。
- p.81 **上下文管理**三种方式：(1) 事件日志转换成 LLM 输入；(2) 用 skill 文件做渐进披露；(3) 压缩（截图示意：LLM 看到的是 system、summary、之后保留的消息）。
- p.82 **安全**：Pi 以进程本身的权限运行，没有弹窗请求许可，相当于一直处于自动模式、没有任何保护。
- p.83 小结：极简；社区有很多扩展；默认工具 bash、read、write、edit；ReAct 风格；用事件日志、渐进披露和压缩管理上下文；没有内置防护。

### 7. 总结（p.84–86）

- 回顾五部分：工作流 vs agent、工作流模式、推理 / 行动模式、上下文模式、Pi 案例。
- p.86 预告：周三讲记忆。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　五种工作流模式（p.15–20）

```mermaid
flowchart TB
    subgraph PC["Prompt chaining"]
        a1["LLM 1"] --> g1{"检查"} --> a2["LLM 2"] --> a3["LLM 3"]
    end
    subgraph RT["Routing"]
        r0["路由器"] --> r1["LLM A"]
        r0 --> r2["LLM B"]
    end
    subgraph PA["Parallelization"]
        p1["LLM 1"] --> pg["聚合"]
        p2["LLM 2"] --> pg
    end
    subgraph OW["Orchestrator-workers"]
        o0["编排者"] --> w1["worker 1"]
        o0 --> w2["worker N"]
        w1 --> s0["综合"]
        w2 --> s0
    end
    subgraph EO["Evaluator-optimizer"]
        gen["生成器"] -- "回答" --> ev["评估器"]
        ev -- "反馈" --> gen
    end
```

### 图 2　Reflexion 的循环（p.38）

```mermaid
flowchart LR
    A["Actor：生成轨迹"] --> E["环境 / 评估器<br/>外部反馈"]
    E --> R["Self-reflection：<br/>把评估写成文字反思"]
    R --> M[("长期记忆")]
    M --> A
```

### 图 3　ReAct 与先规划后执行（p.34、p.48–51）

```mermaid
flowchart TB
    subgraph RA["ReAct：逐步交替"]
        t1["思考"] --> c1["行动"] --> o1["观察"] --> t1
    end
    subgraph PL["ReWOO / LLMCompiler：先规划"]
        pl["规划器：带变量的计划 / 任务 DAG"] --> x1["工具 1"]
        pl --> x2["工具 2（可并行）"]
        x1 --> so["综合作答"]
        x2 --> so
        so -. "LLMCompiler：必要时重规划" .-> pl
    end
```

### 图 4　上下文管理的五种模式（p.61–71）

```mermaid
flowchart LR
    EV[("不可变事件日志")] --> B["每轮重建 LLM 输入"]
    B --> OM["观察遮蔽：截断旧输出"]
    B --> CP["压缩：LLM 总结历史"]
    B --> MO["记忆卸载：写入记忆 / 文件"]
    B --> CI["上下文隔离：子 agent / 渐进披露"]
    OM --> CTX["聚焦且连续的上下文"]
    CP --> CTX
    MO --> CTX
    CI --> CTX
```

## 重点 / 易错点

1. **工作流 vs agent 的本质区别是控制流在哪里**，不是有没有用 LLM 或工具（p.9–12）。真实系统常常两者结合。
2. **evaluator-optimizer 有前提**：反馈必须清晰可表达，LLM 必须有能力给出这种反馈，生成器还得能据此改进（p.20）。
3. **orchestrator-workers 与 parallelization 的区别**：前者的子任务是动态生成的（p.19）。
4. **STORM 的大纲阶段很关键**：去掉后多数指标大幅下降（p.25）。
5. **ReAct 原论文里微调比 prompting 效果好**（p.35）；今天这种能力已在后训练中获得。
6. **单纯的自我纠错可能更差**（p.41）：没有外部反馈时，让 LLM 评判自己的答案不可靠；Reflexion 用环境反馈，CRITIC 用外部工具。
7. **Reflexion 的收益来自反思文字**，而不只是放入过去的轨迹（p.40）。
8. **代码动作**可以用循环、变量和库一次完成多次工具调用，轮数更少（p.44–46）。
9. **上下文管理要兼顾两条原则**：聚焦与连续；频繁改写前缀会破坏 KV cache（p.59）。
10. **观察占了 agent 上下文的大头**（约 84%），所以截断旧观察很划算：成本约减半，效果与 LLM 摘要相当，但也不是在每个模型上都不掉点（p.66–68）。
11. **这些上下文策略可以组合**，不是互斥的（p.71）。
12. **Pi 没有任何内置防护**，以进程权限运行（p.82）；用这类极简 harness 时，安全要靠外部（沙箱、权限）来保证。

## 讨论与思考题

1. 你的课程项目里，哪些部分适合写成工作流，哪些部分需要 agent？画出你的控制流。
2. Routing 可以把简单请求交给弱模型省钱。路由器本身出错的代价是什么？怎样评估路由器？
3. 用 p.24 的方式，把你熟悉的一个 agent 系统（例如 Claude Code 或你的 HW1）拆成五种基本模式的组合。
4. Archon 用架构搜索自动组合推理时技术。和手工设计相比，它需要什么前提（数据、预算、指标）？
5. p.41 显示自我纠错没有提升。为什么推理模型的 “推理中自我纠错” 会不一样？有没有可能只是把同样的问题藏了起来？
6. CodeAct 让模型直接写代码执行。这在安全上带来什么新问题？你会怎样限制它？
7. ReWOO 不看中间观察就把计划写完。在什么样的任务上这会出问题？LLMCompiler 的动态重规划怎样缓解？
8. 观察遮蔽和 LLM 摘要效果接近。什么情况下摘要会明显更好？什么情况下截断会丢掉关键信息？
9. 事件日志 “不可变 + 每轮重建输入” 与直接维护一个消息列表相比，在调试、回放和 KV cache 上各有什么影响？
10. Pi 刻意不做子 agent、权限和 plan 模式。如果你要在 Pi 上做一个扩展，你会先补哪一个？为什么？

## 延伸阅读与资源

**官方指定阅读**

- Yao et al. *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR (2023). [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Schluntz & Zhang. *Building Effective AI Agents*. Anthropic (2024). [文章](https://www.anthropic.com/engineering/building-effective-agents)
- LangChain. *Context Engineering*. LangChain Blog (2025). [文章](https://www.langchain.com/blog/context-engineering-for-agents)
- Shinn et al. *Reflexion: Language Agents with Verbal Reinforcement Learning*. NeurIPS (2023). [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)
- Wang et al. *Executable Code Actions Elicit Better LLM Agents*（CodeAct）. ICML (2024). [arXiv:2402.01030](https://arxiv.org/abs/2402.01030)

**课件中出现的论文与资料**

- Shao et al. *Assisting in Writing Wikipedia-like Articles From Scratch with Large Language Models*（STORM，p.22–25）. [arXiv:2402.14207](https://arxiv.org/abs/2402.14207)
- Saad-Falcon et al. *Archon: An Architecture Search Framework for Inference-Time Techniques*（p.26–29）. [arXiv:2409.15254](https://arxiv.org/abs/2409.15254)
- Huang et al. *Large Language Models Cannot Self-Correct Reasoning Yet*（p.41）. [arXiv:2310.01798](https://arxiv.org/abs/2310.01798)
- Gou et al. *CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing*（p.42）. [arXiv:2305.11738](https://arxiv.org/abs/2305.11738)
- Xu et al. *ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models*（p.48–49）. [arXiv:2305.18323](https://arxiv.org/abs/2305.18323)
- Kim et al. *An LLM Compiler for Parallel Function Calling*（p.50–52）. [arXiv:2312.04511](https://arxiv.org/abs/2312.04511)
- Wang et al. *OpenHands: An Open Platform for AI Software Developers as Generalist Agents*（p.62）. [arXiv:2407.16741](https://arxiv.org/abs/2407.16741) · [事件架构文档](https://docs.openhands.dev/sdk/arch/events)
- Packer et al. *MemGPT: Towards LLMs as Operating Systems*（p.64）. [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
- Lindenbauer et al. *The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management*（p.66–68）. [arXiv:2508.21433](https://arxiv.org/abs/2508.21433)
- Anthropic. *Effective Context Engineering for AI Agents*（p.57）. [文章](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic. *Equipping Agents for the Real World with Agent Skills*（p.70）. [文章](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- Pi 文档：[工具](https://pi.dev/docs/latest/cli#tools) · [压缩](https://pi.dev/docs/latest/compaction)（p.79–81）

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) · [视频](https://youtu.be/JC_pLC5EX_w)

## 与项目的联系

- **对应作业**：HW1 10 月 30 日截止（p.2）。HW1 自己搭 harness 时，本讲的推理模式（ReAct 循环、是否让模型写代码动作）和上下文模式（事件日志、观察截断、压缩）就是要做的设计决策。
- **对应课程项目**：期中 demo 与报告在 11 月初（p.2；日期以官网为准）；期中、期末报告要遵守 ICLR 格式（p.2）。
- **工程检查清单**：
  - 先用最简单的工作流模式解决问题，确实需要灵活性时再引入 agent。
  - 用 evaluator-optimizer 之前，确认反馈能说清楚、评估者有能力评、生成者能据此改。
  - 自我检查要接外部信号（测试、工具、环境反馈），不要只让模型自评。
  - 动作形式考虑代码（循环、变量、库），但要放进沙箱执行。
  - 可并行的独立工具调用尽量并行，减少延迟。
  - 保存不可变的事件日志，每轮从中构建上下文；旧的长观察优先截断，再考虑摘要。
  - 工具和说明按需披露（skill 文件），不要一次塞满初始 prompt。
  - 修改上下文时保护前缀，留意 KV cache 命中率。
- **与相邻讲次的接口**：[L01](./lecture-01.md) 的 ReAct 与 Reflexion；[L02](./lecture-02.md) 的上下文工程、context rot 与 KV cache；[L04](./lecture-04.md) 的工具调用；[L05](./lecture-05.md) 的 LangGraph 与 harness（Pi、OpenHands）；记忆（[L07](./lecture-07.md)）；多 agent（[L08](./lecture-08.md)）；优化（[L09](./lecture-09.md)）。
