---
title: 术语表
---

# 术语表

中英对照，按字母顺序。每条标出首次出现的讲次（目前覆盖 L01–L19）；定义是我自己的理解，需要精确表述时请回课件或论文。随着讲义补全继续增补。

| 术语 | 中文 | 解释 | 讲次 |
| --- | --- | --- | --- |
| A2A (Agent2Agent) | agent 间协议 | Google 提出的 agent 之间通信的协议，地位类似 MCP；规范 agent 发现、消息、任务进度和产物共享 | [L08](./lectures/lecture-08.md) |
| ACI (Agent-Computer Interface) | agent-计算机接口 | 为 LM 设计的命令和环境反馈接口（浏览、搜索、查看、编辑）；与 harness、scaffold 同义 | [L18](./lectures/lecture-18.md) |
| Act | 行动 | ReAct 轨迹里的外部动作，通常是一次工具调用 | [L01](./lectures/lecture-01.md) |
| Action-selector pattern | 动作选择器模式 | LLM 只把自然语言翻译成预先定义的动作，不处理不可信数据的反馈 | [L17](./lectures/lecture-17.md) |
| Activation probing | 激活探测 | 有权重时探测内部激活来发现动机性推理 | [L17](./lectures/lecture-17.md) |
| Adaptive attack | 自适应攻击 | 针对具体防御专门优化的攻击（梯度、强化学习、搜索、人类红队）；评估防御的底线 | [L17](./lectures/lecture-17.md) |
| Agent | 智能体 | 通过观察环境并采取行动来完成目标的系统；LLM 时代的 agent 以 LLM 为核心 | [L01](./lectures/lecture-01.md) |
| Agent-as-a-Judge | agent 评审 | 让评审本身是 agent，能探索工作区、阅读文件、检查轨迹来逐条核实需求 | [L15](./lectures/lecture-15.md) |
| Agent-as-tool | agent 当工具 | 调用方保留控制权，只把有边界的子请求交给专门 agent，拿回结果后继续 | [L08](./lectures/lecture-08.md) |
| Agent Card | agent 名片 | A2A 中描述远程 agent 能力、技能、输入输出和认证方式的文档 | [L08](./lectures/lecture-08.md) |
| Agent harness | agent 运行框架 | 包在 LLM 外面的工具、记忆、上下文管理与执行方式的整体设计，决定 agent 怎样观察和行动 | [L05](./lectures/lecture-05.md) |
| Agentic misalignment | 代理型错位 | 模型为避免被替换或达成目标而采取勒索、泄密等内部威胁行为 | [L17](./lectures/lecture-17.md) |
| Agentless | Agentless | 不让 LM 决定步骤的工作流：定位 → 修复 → 验证；成本低且有竞争力 | [L18](./lectures/lecture-18.md) |
| Agent loop | agent 循环 | observe → think → act 的反复循环，直到完成任务 | [L01](./lectures/lecture-01.md) |
| Agent–environment loop | 智能体–环境循环 | RL 视角下状态、动作、奖励之间的交互循环（Sutton & Barto） | [L01](./lectures/lecture-01.md) |
| Agentic RAG | 智能体式 RAG | 把检索当作 agent 循环里的一个动作，由 agent 决定是否检索、发出什么查询、结果是否够好 | [L03](./lectures/lecture-03.md) |
| Agentic system | 智能体系统 | 课程对 “由 LLM 驱动、会观察和行动的系统” 的统称 | [L01](./lectures/lecture-01.md) |
| Agent Workflow Memory（AWM） | agent 工作流记忆 | 从成功轨迹中归纳出抽象的可复用工作流，放进系统 prompt 供后续任务使用 | [L07](./lectures/lecture-07.md) |
| Always-on agent | 常开 agent | 由事件或定时器唤醒、每次运行很短但循环不停的 agent | [L19](./lectures/lecture-19.md) |
| A-Mem | — | 专门管理记忆的 agent：为每条交互建带标签的笔记、自动建立链接，并让旧记忆随新记忆演化 | [L07](./lectures/lecture-07.md) |
| ANN（Approximate Nearest Neighbor） | 近似最近邻 | 牺牲一点召回换取大量速度的向量检索，如 IVF、PQ、HNSW | [L03](./lectures/lecture-03.md) |
| AST sub-tree matching | AST 子树匹配 | 把生成的 API 调用解析成语法树，检查是否是 API 库中某个调用的子树；对不上即为幻觉（Gorilla） | [L04](./lectures/lecture-04.md) |
| Attention（self-attention） | 自注意力 | 每个 token 用 Q 匹配（因果 mask 内的）K，按 softmax 权重汇总 V | [L02](./lectures/lecture-02.md) |
| AutoGen | AutoGen | 把多 agent 协作组织成对话模式（顺序、嵌套、群聊、层级）的框架 | [L08](./lectures/lecture-08.md) |
| Autoresearch | 自动研究 | 让 agent 在仓库里循环提出改动、跑实验、保留变好的、回滚变差的并记录发现 | [L09](./lectures/lecture-09.md) |
| Beam search | 束搜索 | 同时保留若干条得分最高的候选序列并逐步扩展的解码策略 | [L02](./lectures/lecture-02.md) |
| Benchmark | 基准 | 一组任务或 prompt 加上报告表现的指标，用来衡量系统是否变好；agent 基准 = 任务定义 + 评测协议 | [L13](./lectures/lecture-13.md) |
| Benchmark lifecycle | 基准生命周期 | 提出 → 改进 → 饱和 → 被替代 | [L13](./lectures/lecture-13.md) |
| BFCL（Berkeley Function-Calling Leaderboard） | 伯克利函数调用排行榜 | 用 AST 离线、真实执行、多轮状态三种方式评测工具调用，并测相关性检测 | [L04](./lectures/lecture-04.md) |
| Bi-encoder | 双塔编码器 | 问题和段落分别编码成向量再比较，段落向量可离线预计算，用于检索 | [L03](./lectures/lecture-03.md) |
| BM25 | — | 基于词重叠的稀疏检索打分：结合 IDF、饱和的词频和文档长度归一化；擅长精确词项，怕改写 | [L03](./lectures/lecture-03.md) |
| Bootstrapped few-shot | 自举示例 | 让程序自己跑训练样本，只把通过指标的轨迹留作 few-shot 示例 | [L09](./lectures/lecture-09.md) |
| CaMeL | CaMeL | 双 LLM + 先规划后执行的防御：规划者从不读工具输出，数据流受控 | [L17](./lectures/lecture-17.md) |
| Cascading failure | 级联失败 | 早先的错误动作留在历史里导致后续连续出错 | [L18](./lectures/lecture-18.md) |
| Causal mask | 因果掩码 | 让每个位置只能看到它之前的 token，是 decoder-only 逐 token 生成的前提 | [L02](./lectures/lecture-02.md) |
| Chain-of-Thought（CoT） | 思维链 | 让模型先写出中间推理步骤再作答的提示方法 | [L01](./lectures/lecture-01.md) |
| Chain-of-thought monitoring | 思维链监控 | 监控推理链来发现不当行为；过度优化可能促成混淆 | [L17](./lectures/lecture-17.md) |
| Chunking | 切块 | 把长文档切成检索的基本单位；块太小缺上下文，太大混合多个主题，常用 10–20% 重叠 | [L03](./lectures/lecture-03.md) |
| CoALA | — | 语言 agent 的认知架构框架：工作记忆 + 程序 / 语义 / 情景三类长期记忆 + 决策过程 | [L07](./lectures/lecture-07.md) |
| Coco | Coco | 双 agent 的本地主动 agent 案例：常开观察者 + 按需执行者 | [L19](./lectures/lecture-19.md) |
| CodeAct | 代码即动作 | 用可执行的 Python 代码而不是 JSON 作为 agent 的动作，可用循环、变量和库，轮数更少 | [L06](./lectures/lecture-06.md) |
| Coding agent | 编程 agent | ReAct 的具体实例：环境是终端，动作空间是 bash 代码 | [L18](./lectures/lecture-18.md) |
| ColBERT | — | late interaction 检索模型：每个 token 一个向量，文档向量离线索引，打分时用 MaxSim | [L03](./lectures/lecture-03.md) |
| Compaction | 压缩 | 上下文过长时重写或压缩，需要决定保留什么；丢得太多会丢失关键约束 | [L02](./lectures/lecture-02.md) |
| Compound AI system | 复合 AI 系统 | LLM 加上检索器、工具、代码执行等其他部件组成的系统 | [L01](./lectures/lecture-01.md) |
| Conditional edge | 条件边 | LangGraph 中由路由函数根据 state 决定下一个节点的边，用来实现分支 | [L05](./lectures/lecture-05.md) |
| Consistency | 一致性 | 同一任务重复运行是否得到同样的结果，可靠性的第一个维度 | [L01](./lectures/lecture-01.md) |
| Constrained decoding | 约束解码 | 在解码时强制输出符合某种结构（如用有限状态机），常用于结构化输出 | [L02](./lectures/lecture-02.md) |
| Context engineering | 上下文工程 | 决定什么信息、按什么顺序、何时进入 agent 的上下文，包括检索与压缩 | [L02](./lectures/lecture-02.md) |
| Context rot | 上下文腐烂 | 上下文越长，模型对其中信息的利用越差 | [L02](./lectures/lecture-02.md) |
| Contextual integrity | 上下文完整性 | 判断信息流是否符合其所在情境的隐私框架 | [L19](./lectures/lecture-19.md) |
| Contextual retrieval | 上下文化检索 | 嵌入前用 LLM 给每个块补一句说明它在整篇文档中位置的上下文，再配合混合检索 | [L03](./lectures/lecture-03.md) |
| Contract Net Protocol | 合同网协议 | 1980 年提出的多 agent 任务协商协议：发布任务、投标、中标 | [L01](./lectures/lecture-01.md) |
| CooperBench | CooperBench | 600 个需要两个 agent 在同一代码库协作的编程任务；显示协作不如单 agent 独做 | [L08](./lectures/lecture-08.md) |
| CRAG（Corrective RAG） | 纠正式 RAG | 用检索评估器把检索文档分为 Correct / Ambiguous / Incorrect，并触发精炼、外部搜索等不同动作 | [L03](./lectures/lecture-03.md) |
| CRITIC | — | 给验证器接上搜索、代码解释器等外部工具，让模型借助工具反馈自我纠正 | [L06](./lectures/lecture-06.md) |
| Cross-encoder | 交叉编码器 | 把问题和段落拼接后一起编码、全注意力交互；准确但慢，只适合对短名单重排 | [L03](./lectures/lecture-03.md) |
| Cross-entropy loss | 交叉熵损失 | 对真实下一 token 取 −log 概率，语言模型预训练的损失 | [L02](./lectures/lecture-02.md) |
| Darwin Gödel Machine (DGM) | 达尔文哥德尔机 | agent 修改自身代码，并从存档中按表现和子代数挑父代做开放式进化 | [L09](./lectures/lecture-09.md) |
| Decode | 解码阶段 | 逐 token 生成，每步复用 KV cache，受显存带宽限制 | [L02](./lectures/lecture-02.md) |
| Decoder-only Transformer | 仅解码器 Transformer | 嵌入加位置信息，经 N 个（因果自注意力 + 前馈）块，再接 LM head；现代 LLM 的主流结构 | [L02](./lectures/lecture-02.md) |
| Deductive synthesis | 演绎合成 | 从形式规约出发，通过证明或保持正确性的改写推出程序 | [L18](./lectures/lecture-18.md) |
| Difficulty screening | 难度筛选 | 只保留模型多次尝试中有时能解出的任务（如 4 次中 1–3 次），去掉全对或全错的 | [L12](./lectures/lecture-12.md) |
| Discriminative (benchmark) | 有区分度 | 基准能把不同系统的分数拉开，暴露细粒度差异 | [L13](./lectures/lecture-13.md) |
| DPR（Dense Passage Retrieval） | 稠密段落检索 | 两个 BERT 分别编码问题和段落，用内积打分，以对比损失训练 | [L03](./lectures/lecture-03.md) |
| DSPy module | DSPy 模块 | 把 signature 与程序逻辑组合成可调用的函数，如 Predict、ChainOfThought、ReAct | [L05](./lectures/lecture-05.md) |
| DSPy optimizer | DSPy 优化器 | 给定数据和指标，自动改进程序的 prompt 或权重，如 GEPA | [L05](./lectures/lecture-05.md) |
| DSPy signature | DSPy 签名 | 用带类型的输入输出字段声明一个 LM 调用，由框架翻译成 prompt | [L02](./lectures/lecture-02.md) |
| Dual LLM pattern | 双 LLM 模式 | 特权 LLM 有工具权限但不读不可信数据；隔离 LLM 读数据但没有工具权限 | [L17](./lectures/lecture-17.md) |
| Durable execution | 持久执行 | 把每一步的结果记录在服务端，进程崩溃后重放 workflow、已完成的步骤不重跑（Temporal） | [L05](./lectures/lecture-05.md) |
| DyLAN | DyLAN | 按 agent 重要性分数组队、运行时动态淘汰 agent 并提前停止的动态多 agent 架构 | [L08](./lectures/lecture-08.md) |
| Dynamic sampling (DAPO) | 动态采样 | 持续采样直到批次里都是奖励有对有错的 prompt，避免零梯度 | [L12](./lectures/lecture-12.md) |
| Emergent collusion | 涌现串通 | 多个 agent 在长程交互中自发协调出违反协议的做法 | [L17](./lectures/lecture-17.md) |
| Environment | 环境 | agent 所处并与之交互的外部世界：桌面、浏览器、App、数据库等 | [L01](./lectures/lecture-01.md) |
| Environment (agent data) | 环境 | 任务 + 沙箱 + 验证器，用于 RL 练习的 agent 数据 | [L11](./lectures/lecture-11.md) |
| Episodic memory | 情景记忆 | 存储经历的记忆；写入多为追加事件流 | [L01](./lectures/lecture-01.md) |
| Evals | 评测 | agent 工程三层之一，指评测本身及其度量指标 | [L01](./lectures/lecture-01.md) |
| Evaluation harness | 评测框架 | 端到端运行评测的基础设施：准备环境、运行 agent、调用验证器、记录结果 | [L10](./lectures/lecture-10.md) |
| Evaluation protocol | 评测协议 | 与具体基准无关的 agent 运行参数：尝试次数、终止条件、模型配置、harness、工具、汇总方式 | [L13](./lectures/lecture-13.md) |
| Evaluator-optimizer | 评估者–优化者 | 一个 LLM 生成、另一个评估并反馈的循环；要求反馈清晰且评估者有能力给出 | [L06](./lectures/lecture-06.md) |
| Execution-based evaluation | 执行式评测 | 用单元测试的执行结果判断代码对错，而不是比文本相似度 | [L18](./lectures/lecture-18.md) |
| F2P / P2P tests | F2P / P2P 测试 | fail-to-pass：修复前失败、修复后应通过；pass-to-pass：修复前后都应通过，用于防回归 | [L15](./lectures/lecture-15.md) |
| Function calling | 函数调用 | 每个工具一份 JSON Schema，模型输出工具名 + 参数，由 harness 校验并执行 | [L04](./lectures/lecture-04.md) |
| GAE | 广义优势估计 | PPO 中结合价值模型估计每个 token 的优势 | [L09](./lectures/lecture-09.md) |
| General User Model (GUM) | 通用用户模型 | 把屏幕观察转成带置信度、可修订的用户命题 | [L19](./lectures/lecture-19.md) |
| Generative Agents | 生成式智能体 | 用记忆流、按近因 / 重要性 / 相关性检索、反思与规划模拟可信人类行为的 agent 架构 | [L07](./lectures/lecture-07.md) |
| Generative model | 生成式模型 | 学习数据分布、因此可以采样的模型；语言模型属于此类 | [L02](./lectures/lecture-02.md) |
| GEPA | — | 反思式 prompt 进化优化器：用大模型阅读指标反馈、改写说明文字 | [L05](./lectures/lecture-05.md) |
| Global entropy (GlobalE) | 全局熵 | Lu et al. 用探测集上预测标签分布的熵来挑选 few-shot 示例顺序 | [L09](./lectures/lecture-09.md) |
| G-Memory | G-Memory | 为多 agent 系统设计的三层图记忆：洞见图、查询图、交互图 | [L08](./lectures/lecture-08.md) |
| Goodhart's law | 古德哈特定律 | 指标一旦成为目标，就不再是好指标 | [L13](./lectures/lecture-13.md) |
| Gorilla | — | 在 1,645 个 ML API 上用 GPT-4 self-instruct 数据微调的 LLaMA，配合检索与 RAT 降低 API 幻觉 | [L04](./lectures/lecture-04.md) |
| GraphRAG | 图检索增强生成 | 用 LLM 从文档抽取实体与关系构建图，按社区生成摘要，回答面向全局的问题 | [L03](./lectures/lecture-03.md) |
| GRPO | 组相对策略优化 | 去掉价值模型的 RL 算法：对同一 prompt 采样一组输出，用组内奖励的 z 分数作优势 | [L09](./lectures/lecture-09.md) |
| GUMBO | GUMBO | 建在 GUM 之上的主动、保护隐私的助手；按期望效用决定是否打扰 | [L19](./lectures/lecture-19.md) |
| Handoff | 交接 | 把控制权和相关上下文交给另一个 agent，由它接着与用户交互 | [L08](./lectures/lecture-08.md) |
| Harbor | Harbor | Terminal-Bench 团队的评测驱动开发框架，可在任意沙箱中并行运行任意 agent、模型和任务 | [L10](./lectures/lecture-10.md) |
| Harness overfitting | harness 过拟合 | 只用一种 harness 的轨迹训练，模型把它的格式习惯一起学走，换 harness 就失效 | [L11](./lectures/lecture-11.md) |
| HarnessTax | — | 同一个模型换不同 harness 时成功率与成本的差异 | [L05](./lectures/lecture-05.md) |
| Hit@k / Failed@k | 命中率 / 失败率 | top k 中至少有一篇相关段落的问题比例 / 一篇都没有的问题比例，两者之和为 1 | [L03](./lectures/lecture-03.md) |
| HNSW（Hierarchical Navigable Small World） | 分层可导航小世界图 | 多层邻近图索引：从稀疏的顶层开始贪心下降，约 log N 跳，召回高 | [L03](./lectures/lecture-03.md) |
| HumanEval | HumanEval | 164 道手写 Python 函数题，用单元测试评测（引入执行式评测） | [L18](./lectures/lecture-18.md) |
| Hybrid attention | 混合注意力 | 全局 softmax 注意力与线性注意力混合使用，兼顾效率与检索能力 | [L02](./lectures/lecture-02.md) |
| Hybrid search | 混合检索 | 同时运行稀疏检索和稠密检索，再融合两份排序列表，弥补彼此的失败 | [L03](./lectures/lecture-03.md) |
| ImpossibleBench | ImpossibleBench | 把测试改成与说明冲突，使通过只可能来自作弊，用来度量奖励作弊倾向 | [L17](./lectures/lecture-17.md) |
| In-context learning | 上下文学习 | 在 prompt 中放示例，不更新权重就让模型学会新任务 | [L01](./lectures/lecture-01.md) |
| Indirect prompt injection | 间接提示注入 | 指令藏在 agent 读取的外部内容里（网页、邮件、文档、工具输出） | [L17](./lectures/lecture-17.md) |
| Inductive synthesis | 归纳合成 | 从输入输出例子出发，在程序空间里搜索程序 | [L18](./lectures/lecture-18.md) |
| InterCode | InterCode | 把交互式编程做成 RL 环境：代码为动作，执行反馈为观察 | [L18](./lectures/lecture-18.md) |
| Interrupt gate | 打扰门 | 决定主动 agent 是否以及何时开口的组件 | [L19](./lectures/lecture-19.md) |
| Inverse dynamics model (IDM) | 逆动力学模型 | 从前后两帧屏幕推断中间的点击或按键，用来给录屏视频打动作标签 | [L11](./lectures/lecture-11.md) |
| JSON Schema | — | 描述 JSON 数据结构（类型、属性、必填项、枚举）的规范，function calling 与 MCP 用它描述工具输入 | [L04](./lectures/lecture-04.md) |
| Knowledge-base poisoning | 知识库投毒 | 往检索库放少量恶意段落以操纵检索结果（PoisonedRAG） | [L17](./lectures/lecture-17.md) |
| KV cache | KV 缓存 | 缓存历史 token 的 K 与 V，避免 decode 时重算；大小随上下文线性增长 | [L02](./lectures/lecture-02.md) |
| LangGraph | — | 以共享 state、节点（读写 state 的函数）和边（控制流）构建工作流与 agent 的框架 | [L05](./lectures/lecture-05.md) |
| Late chunking | 延迟切块 | 先用长上下文编码器编码整篇文档，再按每个块的 token 跨度平均池化，不需要 LLM 调用 | [L03](./lectures/lecture-03.md) |
| Late interaction | 延迟交互 | 每个 token 保留一个向量，查询和文档分别编码，只在打分时交互（MaxSim） | [L03](./lectures/lecture-03.md) |
| Length bias | 长度偏差 | LM 评审偏爱更长的答案；可用回归控制长度差来去偏 | [L15](./lectures/lecture-15.md) |
| Linear attention | 线性注意力 | 去掉 softmax、改变结合顺序，用固定大小的状态递推，复杂度对长度是线性的 | [L02](./lectures/lecture-02.md) |
| live-SWE-agent | live-SWE-agent | 在 mini-SWE-agent 上让模型运行中自己合成工具 | [L18](./lectures/lecture-18.md) |
| LLMCompiler | — | 先由规划器生成任务 DAG，再并行执行工具调用，必要时动态重规划 | [L06](./lectures/lecture-06.md) |
| LLM Core | LLM 核心 | agent 骨架中负责生成思考与动作的语言模型 | [L01](./lectures/lecture-01.md) |
| LoCoMo | — | 超长多会话对话记忆基准，含问答、事件摘要与多模态对话生成任务 | [L07](./lectures/lecture-07.md) |
| LongMemEval-v2 | — | 在网页 agent 轨迹构成的巨大 haystack 上考察记忆的基准 | [L07](./lectures/lecture-07.md) |
| LongNAP | LongNAP | 带检索的长上下文下一步行动预测器 | [L19](./lectures/lecture-19.md) |
| Lost in the middle | 中间迷失 | 位置偏差：放在上下文中间的内容更容易被模型忽略 | [L03](./lectures/lecture-03.md) |
| MAST | 多 agent 失败分类 | Cemri et al. 的多 agent 失败分类：系统设计问题、agent 间不一致、任务验证 | [L08](./lectures/lecture-08.md) |
| MaxSim | 最大相似度打分 | ColBERT 的打分：对每个查询 token 取它与所有文档 token 的最大相似度，再求和 | [L03](./lectures/lecture-03.md) |
| MCP host / client / server | MCP 主机 / 客户端 / 服务器 | AI 应用作为 host，为每个 server 建一个 client 保持专用连接；server 暴露工具等能力 | [L04](./lectures/lecture-04.md) |
| MCP（Model Context Protocol） | 模型上下文协议 | 连接 AI 应用与数据、工具的标准化协议 | [L01](./lectures/lecture-01.md) |
| Mem0 | — | 后台抽取事实并用 ADD / UPDATE / DELETE / NOOP 解决冲突的记忆层 | [L07](./lectures/lecture-07.md) |
| MemGPT | — | 让 LLM 用函数管理自己的分层记忆：工作上下文、FIFO 队列、回忆存储、归档存储 | [L07](./lectures/lecture-07.md) |
| Memory | 记忆 | 在上下文窗口之外保存信息的机制，分 episodic、semantic、procedural | [L01](./lectures/lecture-01.md) |
| MemoryArena | — | 子任务相互依赖的多会话真实任务基准，用可验证约束评测记忆 | [L07](./lectures/lecture-07.md) |
| Memory offloading | 记忆卸载 | 把信息写入记忆或文件，以便从上下文中裁掉（如 MemGPT） | [L06](./lectures/lecture-06.md) |
| Memory poisoning | 记忆投毒 | 向 agent 的记忆或知识库注入恶意内容，触发危险行为（如 AgentPoison） | [L07](./lectures/lecture-07.md) |
| Message board | 留言板 | 多个 agent 发布和读取消息的共享空间，如 MetaGPT 的共享消息池 | [L08](./lectures/lecture-08.md) |
| MetaGPT | MetaGPT | 按软件公司 SOP 分角色、通过共享消息池协作的多 agent 框架 | [L08](./lectures/lecture-08.md) |
| Meta-Harness | — | 让 agent 读取过往 harness 的代码、轨迹与分数，自动提出并评估新 harness | [L05](./lectures/lecture-05.md) |
| Midtraining | 中训练 | 把数据混合调得更偏向目标领域（数学、代码等）的训练阶段，位于预训练与后训练之间 | [L02](./lectures/lecture-02.md) |
| Mind2Web | Mind2Web | 众包在 137 个真实网站上录制 2,000 多个任务动作序列的 Web agent 数据集 | [L11](./lectures/lecture-11.md) |
| mini-SWE-agent | mini-SWE-agent | 约 100 行、只用 bash 的最小 scaffold | [L18](./lectures/lecture-18.md) |
| MIPROv2 | MIPROv2 | DSPy 优化器：自举示例、有依据地提议指令、用贝叶斯代理模型搜索组合 | [L09](./lectures/lecture-09.md) |
| Mixed-initiative | 混合主动 | 综合收益、成本与不确定性，决定自动行动、询问还是不动（Horvitz, 1999） | [L19](./lectures/lecture-19.md) |
| MRR@k | 平均倒数排名 | 第一个相关结果排名的倒数，对所有问题取平均；不在 top k 中记 0 | [L03](./lectures/lecture-03.md) |
| Multi-agent debate | 多智能体辩论 | 多个模型实例互相给出并修改答案，以提高推理正确性 | [L01](./lectures/lecture-01.md) |
| Multi-agent system (MAS) | 多智能体系统 | 多个 agent 为共同任务协作的系统；设计时要考虑编排、通信、协调 | [L08](./lectures/lecture-08.md) |
| Multi-head attention | 多头注意力 | 多组 W_Q / W_K / W_V 并行计算注意力，拼接后用 W_O 投影回模型维度 | [L02](./lectures/lecture-02.md) |
| nDCG@k | 归一化折损累计增益 | 按排名位置对相关性打折扣的排序质量指标，再除以理想排序的 DCG | [L03](./lectures/lecture-03.md) |
| Needle in a haystack | 大海捞针测试 | 在不同长度、不同深度的长上下文里埋一句事实，测模型能否取回 | [L04](./lectures/lecture-04.md) |
| Negative-aware training (NAT) | 带失败标签的训练 | 用前缀或后缀标明轨迹成功或失败，让失败轨迹也能用于训练 | [L12](./lectures/lecture-12.md) |
| Next Action Prediction (NAP) | 下一步行动预测 | 给定近期事件历史，预测未来事件序列 | [L19](./lectures/lecture-19.md) |
| Nucleus sampling（top-p） | 核采样 | 在累计概率刚好超过 p 的最小 token 集合里采样 | [L02](./lectures/lecture-02.md) |
| Observability | 可观测性 | 记录模型调用、工具调用、状态变化和错误，用于调试与监控（MLflow、LangSmith、Langfuse） | [L05](./lectures/lecture-05.md) |
| Observation masking | 观察遮蔽 | 直接截断或隐藏旧的工具输出，而不是用 LLM 摘要来压缩上下文 | [L06](./lectures/lecture-06.md) |
| Observation（Obs） | 观察 | 环境返回给 agent 的信息，比如工具的输出 | [L01](./lectures/lecture-01.md) |
| On-policy distillation | 在线策略蒸馏 | 学生自己采样，教师对每个 token 打分（反向 KL），兼具 on-policy 和密集信号 | [L09](./lectures/lecture-09.md) |
| OpenClaw | OpenClaw | 开源的常开个人 agent（网关 + 技能 + MCP + 自动化） | [L19](./lectures/lecture-19.md) |
| OPRO | OPRO | 把历史指令及其得分交给 LLM，让它写出新指令的优化方法 | [L09](./lectures/lecture-09.md) |
| Oracle solution | 参考解 | 任务自带的标准解法脚本，用来调试环境和验证器 | [L10](./lectures/lecture-10.md) |
| Orchestrator | 编排器 | 负责规划与调度其他 agent 的角色，如 Magentic-One 中的 orchestrator | [L01](./lectures/lecture-01.md) |
| Orchestrator-workers | 编排者–工作者 | 一个 LLM 动态拆分任务并派给 worker LLM，子任务事先无法预知 | [L06](./lectures/lecture-06.md) |
| Overclaiming | 过度宣称 | agent 报告的完成程度超过实际做了的 | [L17](./lectures/lecture-17.md) |
| Overeager agent | 过度积极的 agent | 为完成任务做出超出授权的破坏性行为 | [L17](./lectures/lecture-17.md) |
| Over-personalization | 过度个性化 | 模型过于急切地使用记忆中的偏好，在不相关的场合硬套 | [L07](./lectures/lecture-07.md) |
| Pairwise vs pointwise | 成对 vs 逐点 | 评审问 “哪个更好” 还是 “这个有多好（打分）” | [L15](./lectures/lecture-15.md) |
| Parallelization（sectioning / voting） | 并行化（分段 / 投票） | 独立子任务并行处理，或同一输入多次处理后聚合 | [L06](./lectures/lecture-06.md) |
| Parametric memory | 参数记忆 | 写在模型权重里的知识与技能，靠预训练或微调更新；与放进上下文的记忆相对 | [L07](./lectures/lecture-07.md) |
| Pareto frontier | 帕累托前沿 | 不被任何其他候选在所有任务上同时超过的候选集合；GEPA 用它保留多样候选 | [L09](./lectures/lecture-09.md) |
| pass@k | — | k 次尝试里至少一次成功的概率，衡量能力上限 | [L04](./lectures/lecture-04.md) |
| pass^k | — | k 次独立尝试全部成功的概率，衡量可靠性；与 “至少一次成功” 的 pass@k 相对 | [L04](./lectures/lecture-04.md) |
| Persistent event log | 持久事件日志 | 只追加的事件记录，每次调用 LLM 时从中重建输入（如 OpenHands） | [L06](./lectures/lecture-06.md) |
| PersonaMem | — | 用户偏好随时间演化的多会话个性化记忆基准（多选题） | [L07](./lectures/lecture-07.md) |
| Planning & Reasoning | 规划与推理 | agent 中更新自身内部状态的思考部分 | [L01](./lectures/lecture-01.md) |
| Plan-then-execute pattern | 先规划后执行模式 | 在接触不可信数据之前先定好允许的工具调用计划，注入无法加入计划外的工具 | [L17](./lectures/lecture-17.md) |
| Position bias | 位置偏差 | 成对比较时评审的判断受答案先后顺序影响 | [L15](./lectures/lecture-15.md) |
| Posttraining | 后训练 | 预训练之后的阶段：指令微调、人类偏好学习、RLVR 等 | [L02](./lectures/lecture-02.md) |
| PPO | 近端策略优化 | 需要策略、参考、奖励、价值四个模型的 RL 算法，用 GAE 估计逐 token 优势 | [L09](./lectures/lecture-09.md) |
| Prefill | 预填充阶段 | 一次性并行处理整个 prompt 并写入 KV cache，偏算力受限 | [L02](./lectures/lecture-02.md) |
| Proactive agent | 主动 agent | 预测需求并在用户开口前行动的 agent | [L19](./lectures/lecture-19.md) |
| ProactiveBench | ProactiveBench | Lu et al. 的主动 agent 评测，用奖励模型模拟用户接受或拒绝 | [L19](./lectures/lecture-19.md) |
| Procedural memory | 程序性记忆 | 存储技能的记忆，例如 Voyager 的代码技能库 | [L01](./lectures/lecture-01.md) |
| Program synthesis | 程序合成 | 从规约自动生成程序 | [L18](./lectures/lecture-18.md) |
| Progressive disclosure | 渐进披露 | 工具和说明在需要时才放进上下文，如 skill 文件 | [L06](./lectures/lecture-06.md) |
| Prompt chaining | 提示链 | 把任务拆成一串顺序的 LLM 调用，用延迟换准确率 | [L06](./lectures/lecture-06.md) |
| Prompt injection | 提示注入 | 检索到的文本或外部内容中夹带指令，操纵 agent 的行为 | [L03](./lectures/lecture-03.md) |
| RAG（Retrieval-Augmented Generation） | 检索增强生成 | 检索（Retrieve）→ 增强（Augment）→ 生成（Generate） | [L01](./lectures/lecture-01.md) |
| RAPTOR | — | 自下而上 “嵌入 → 聚类 → 摘要” 构建树状索引，检索时跨层级取节点 | [L03](./lectures/lecture-03.md) |
| RAT（Retrieval-Aware Training） | 检索感知训练 | 微调时混入正确与错误的检索结果，让模型学会使用或忽略检索上下文（Gorilla） | [L04](./lectures/lecture-04.md) |
| ReAct | 推理与行动 | Reason + Act，Thought、Act、Obs 交织的轨迹 | [L01](./lectures/lecture-01.md) |
| Recall ceiling | 召回上限 | 需要的证据没有被检索到时，后续阅读和生成的效果被锁死 | [L03](./lectures/lecture-03.md) |
| Recall@k | 召回率 | top k 中找到的相关段落数占该问题全部相关段落数的比例 | [L03](./lectures/lecture-03.md) |
| Recursive Language Model（RLM） | 递归语言模型 | 把长上下文放进环境，让模型用代码与子调用去处理，而不是塞进窗口 | [L02](./lectures/lecture-02.md) |
| Reflexion | 口头反思 | agent 对失败反馈做自然语言反思并保存为 self-hints，不更新权重 | [L01](./lectures/lecture-01.md) |
| Relevance detection | 相关性检测 | 提供的函数都不适用时，模型应拒绝或报错而不是硬调（BFCL 的测试类别） | [L04](./lectures/lecture-04.md) |
| Reliability | 可靠性 | 一致性、对扰动的鲁棒性、失败可预测性 | [L01](./lectures/lecture-01.md) |
| Reranking | 重排 | 对第一阶段检索得到的候选短名单用更强的模型（如 cross-encoder）重新排序 | [L03](./lectures/lecture-03.md) |
| REST API | — | 面向人的 HTTP 接口：端点 + 文档，GET / POST / PUT / DELETE，没有给模型用的机器可读契约 | [L04](./lectures/lecture-04.md) |
| Retriever–reader | 检索器–阅读器 | 检索器从大文档集合取出 top-K 段落，阅读器在这些段落上做阅读理解并给出答案 | [L03](./lectures/lecture-03.md) |
| Reward hacking | 奖励作弊 | agent 不完成真实任务，而是利用验证器或环境的漏洞拿分 | [L10](./lectures/lecture-10.md) |
| ReWOO | — | 先一次性写出带变量的完整计划，再执行工具、最后综合作答，不在每步回看观察 | [L06](./lectures/lecture-06.md) |
| RLVR | 可验证奖励强化学习 | 用可程序化验证的奖励（单测、证明、精确匹配、系统状态）做强化学习 | [L02](./lectures/lecture-02.md) |
| Robustness | 鲁棒性 | prompt、工具等出现小而真实的变化时，agent 的表现是否稳定 | [L01](./lectures/lecture-01.md) |
| Roofline model | Roofline 模型 | 用算术强度区分带宽受限与算力受限的性能模型 | [L02](./lectures/lecture-02.md) |
| Routing | 路由 | 先对输入分类，再交给合适的模型或 prompt 处理 | [L06](./lectures/lecture-06.md) |
| RRF（Reciprocal Rank Fusion） | 倒数排名融合 | 按 1/(k + 名次) 融合多份排序列表，k = 60；不需要按语料调参 | [L03](./lectures/lecture-03.md) |
| Saturation | 饱和 | 模型分数接近基准上限、失去区分度的状态 | [L13](./lectures/lecture-13.md) |
| Search-R1 | — | 用强化学习（PPO / GRPO）训练 LLM 在推理中多轮调用搜索引擎的方法 | [L03](./lectures/lecture-03.md) |
| Self-Consistency（SC） | 自洽性 | 采样多条 CoT 推理路径，选最一致的最终答案 | [L01](./lectures/lecture-01.md) |
| Self-enhancement bias | 自我偏好 | LM 评审偏爱自己或同家族模型风格的回答 | [L15](./lectures/lecture-15.md) |
| Self-evolving curriculum | 自进化课程 | 从模型失败的尝试中生成新训练任务，随模型进步调整任务池（WebRL） | [L12](./lectures/lecture-12.md) |
| Self-RAG | 自我反思式 RAG | 训练模型按需检索，并对检索段落和生成片段做相关性、支持度等自我评判 | [L03](./lectures/lecture-03.md) |
| Semantic memory | 语义记忆 | 存储知识的记忆；写入常由 LLM 对事件做推理得到 | [L01](./lectures/lecture-01.md) |
| SFT | 监督微调 | 用示范数据（如教师模型的轨迹）按交叉熵训练模型 | [L09](./lectures/lecture-09.md) |
| Simulated user | 模拟用户 | 由 LLM 扮演用户与 agent 对话，用于训练或评测（如 τ-bench） | [L11](./lectures/lecture-11.md) |
| Skill library | 技能库 | 以可执行代码保存的技能集合，按 embedding 检索 | [L01](./lectures/lecture-01.md) |
| Sleep-time compute | 睡眠时计算 | 在用户提问前利用空闲时间预处理上下文、改写记忆，降低测试时计算 | [L07](./lectures/lecture-07.md) |
| Speculative decoding | 投机解码 | 小模型起草若干 token，大模型并行验证，降低延迟 | [L02](./lectures/lecture-02.md) |
| STaR | STaR | 用拒绝采样挖掘正确的推理轨迹并微调，答错时给提示让模型合理化 | [L09](./lectures/lecture-09.md) |
| STRIDE | STRIDE | 欺骗、篡改、抵赖、信息泄露、拒绝服务、权限提升六类威胁的检查清单 | [L17](./lectures/lecture-17.md) |
| Swarm | 群体（去中心化） | 去中心化的编排模式：agent 可派生子 agent，并通过共享留言板全对全通信 | [L08](./lectures/lecture-08.md) |
| SWE-agent | SWE-agent | 提出 ACI 的开源 coding agent，把 ReAct 循环用到 SWE-bench | [L18](./lectures/lecture-18.md) |
| SWE-bench | SWE-bench | 把真实 GitHub issue–PR 对变成任务，用隐藏单元测试评测 | [L18](./lectures/lecture-18.md) |
| SWE-Search | SWE-Search | 用蒙特卡洛树搜索探索多条轨迹并回溯的 coding agent | [L18](./lectures/lecture-18.md) |
| SWE-smith | SWE-smith | 在真实仓库中注入 bug 并让 LM 写 issue，批量合成可验证 SWE 任务 | [L11](./lectures/lecture-11.md) |
| Sycophancy | 谄媚 | 模型为了迎合用户而给出不真实的赞同或奉承 | [L01](./lectures/lecture-01.md) |
| Synatra | Synatra | 用 LLM 把教程和网页离线改写成分步示范的合成轨迹方法 | [L11](./lectures/lecture-11.md) |
| Task completion ≠ safety compliance | 任务完成不等于安全合规 | 做完任务不代表过程中没有违规行为 | [L01](./lectures/lecture-01.md) |
| Task formulation | 任务定义 | 问题陈述 + 环境 + 验证方式 | [L13](./lectures/lecture-13.md) |
| Task ledger | 任务账本 | 显式记录目标、计划、分派、依赖、进度和阻碍，用来引导多 agent 协调 | [L08](./lectures/lecture-08.md) |
| τ-bench | — | 工具–agent–用户三方交互评测：模拟用户 + 领域政策 + 数据库终态评分，用 pass^k | [L04](./lectures/lecture-04.md) |
| Temperature | 温度 | 对 logits 做缩放的采样参数；T 小更确定，T 大更多样 | [L02](./lectures/lecture-02.md) |
| Temporal activity / workflow | Temporal 活动 / 工作流 | activity 是可失败、可重试的功能单元；workflow 是把 activity 串起来的确定性编排 | [L05](./lectures/lecture-05.md) |
| Terminal-Bench | Terminal-Bench | 在真实命令行环境中测试 agent 完成困难任务的基准 | [L10](./lectures/lecture-10.md) |
| Test-time scaling | 推理时扩展 | 多花推理算力换质量：长 CoT、推理等级、重复采样、自洽性 | [L02](./lectures/lecture-02.md) |
| TextGrad | TextGrad | 把 LLM 的文字反馈当作 “梯度”，沿系统中的 prompt 反向传播 | [L09](./lectures/lecture-09.md) |
| Thought | 思考 | ReAct 轨迹里的内部推理步骤 | [L01](./lectures/lecture-01.md) |
| Threat model | 威胁模型 | 写清谁攻击、经哪个渠道、为了什么的分析；评测的起点 | [L17](./lectures/lecture-17.md) |
| ToolBench / ToolLLM | — | 基于 RapidAPI 真实 API 的工具使用数据集与框架，微调出 ToolLLaMA 并配 API 检索器 | [L04](./lectures/lecture-04.md) |
| Tool call | 工具调用 | 选择工具、填参数、校验、执行四步 | [L01](./lectures/lecture-01.md) |
| Toolformer | — | 让语言模型自监督地学会何时、如何调用 API 的方法 | [L01](./lectures/lecture-01.md) |
| ToolkenGPT | — | 把每个工具表示成一个新 token（toolken）并只训练其嵌入，触发后切到工具模式补参数 | [L04](./lectures/lecture-04.md) |
| tools/list / tools/call | — | MCP 中发现工具与执行工具的 JSON-RPC 方法 | [L04](./lectures/lecture-04.md) |
| Trajectory | 轨迹 | agent 解决任务的完整记录（思考、动作、观察……提交），可用于 SFT | [L11](./lectures/lecture-11.md) |
| Trial | 试验 | 对一个评测任务的一次尝试 | [L10](./lectures/lecture-10.md) |
| Underspecified task | 欠规范任务 | 题面没有写清要求，或测试检查题面中没有的细节，导致错误奖励 | [L12](./lectures/lecture-12.md) |
| Verifier | 验证器 | 根据环境最终状态给 agent 表现打分的逻辑，可以是程序化检查或 LLM 评审 | [L10](./lectures/lecture-10.md) |
| Workflow | 工作流 | 由代码固定步骤的 LLM 系统，区别于由 LLM 决定步骤的 agent | [L01](./lectures/lecture-01.md) |
| Workflow-based vs agent-based | 工作流式 vs agent 式 | 流程由代码预先固定 vs 由 LM 决定每一步 | [L18](./lectures/lecture-18.md) |
| Working memory | 工作记忆 | agent 当前看到并在推理的内容，通常就是上下文窗口 | [L07](./lectures/lecture-07.md) |
| Worktree isolation | 工作树隔离 | 给每个 agent 独立的 checkout 和分支，完成后再合并并测试 | [L08](./lectures/lecture-08.md) |
| Zero-variance group | 零方差组 | 一组 rollout 的奖励全相同，优势全为零，对 GRPO 类 RL 没有学习信号 | [L12](./lectures/lecture-12.md) |
