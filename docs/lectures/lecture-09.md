---
title: "L09 Optimization"
lecture: 9
date: "2026-10-21"
status: complete
theme: "Optimization"
speakers: "Diyi Yang、Michael Ryan、John Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture09.pdf"
video: "https://youtu.be/e_m99aR7_3Q"
tags:
  - optimization
  - dspy
  - gepa
  - rl
  - distillation
---

# L09 Optimization

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 125 页，页面上没有印页码；文中的 “p.N” 指 PDF 的页序。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：优化让我们用数据和评测来表达意图、改进系统；这一讲先讲什么时候值得优化（数据、系统、评测三者缺一不可，优化主要用于 “最后一公里” 的适配），然后讲两大类方法——上下文优化（few-shot 排序与自举推理、OPRO、MIPROv2、TextGrad、GEPA）和权重优化（SFT、PPO / GRPO、on-policy 蒸馏），再看让 agent 自己当优化器（Darwin Gödel Machine、Meta-Harness、autoresearch），最后讨论什么情况下改 prompt、什么情况下改权重。

**学习目标（p.5）**：

- 判断 AI 系统什么时候该用优化；
- 描述常见的上下文优化和权重优化算法；
- 区分各种优化策略分别适合什么时候用。

**本讲结构（p.6，课件用同一条导航栏分隔各部分）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 开场 | 通知；小测验：哪个 prompt 最好 | p.1–6 |
| 优化的前提 | 三根支柱；什么时候优化；好处 | p.7–11 |
| 上下文优化 | few-shot 优化（排序、STaR、DSPy 自举）；反思式优化（OPRO、MIPROv2 详解、TextGrad、GEPA） | p.12–69 |
| 权重优化 | SFT（OpenThoughts-Agent、FireAct）；RL（PPO vs GRPO）；on-policy 蒸馏 | p.70–104 |
| 用 agent 做优化 | Darwin Gödel Machine；Meta-Harness；autoresearch | p.105–116 |
| 选哪种策略 | BetterTogether；样本效率与数据规模；各自适用场景 | p.117–122 |
| 总结 | 回顾；预告嘉宾讲座 | p.123–125 |

**读完你应该能回答**：

1. 优化 AI 系统需要哪三样东西？什么时候值得优化？
2. few-shot 示例的顺序为什么重要？DSPy 怎样在没有人工推理的情况下 “自举” 出带推理的示例？
3. MIPROv2 的三个步骤是什么？它给提议 prompt 的 LM 提供了哪些 “依据”？
4. TextGrad 和 GEPA 怎样利用 LLM 的反思来改 prompt？GEPA 的 “Pareto” 指什么？
5. PPO 和 GRPO 在需要的模型数量、训练成本、优势估计上有什么不同？
6. SFT、RL、on-policy 蒸馏在轨迹来源和奖励信号上有什么区别？
7. 让 agent 当优化器需要什么条件？最关键的是控制什么？
8. 什么时候选上下文优化，什么时候选权重优化？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| 优化的三根支柱 | 数据、系统（或模型）、评测指标，三者缺一不可 | p.8 |
| 最后一公里适配 | 通用模型给出好的通用解，优化针对你的具体场景做适配 | p.9 |
| Few-shot 排序 | 示例顺序会显著影响结果；可以用无标签探测集上的熵来挑选好的顺序 | p.15–18 |
| 自举推理（bootstrapping） | 让模型自己生成推理，只保留通过指标的轨迹作为示例（STaR、DSPy） | p.19–22 |
| OPRO | 把过去的指令及其得分给 LLM 看，让它写出新指令 | p.24–25 |
| MIPROv2 | 自举示例 → 有依据地提议指令 → 用贝叶斯代理模型搜索指令与示例的组合 | p.26–63 |
| TextGrad | 让 LLM 反思输出哪里可以改进，把这种文字 “梯度” 反向传给系统里的各个 prompt | p.64 |
| GEPA | 反思式 prompt 进化，并按 Pareto 前沿挑选候选 | p.65–68 |
| SFT（agent） | 让教师模型完成任务，用它的轨迹训练学生模型 | p.74–79 |
| RL（agent） | 让学生自己做任务，按任务是否成功给奖励；可验证性是关键 | p.81–82 |
| PPO | 需要策略、参考、奖励、价值四个模型，用 GAE 估计每个 token 的优势 | p.84–87 |
| GRPO | 去掉价值模型，对同一 prompt 采样一组输出，用组内奖励的 z 分数作为优势 | p.88–93 |
| On-policy 蒸馏 | 学生自己采样，教师对学生的每个 token 给出密集的打分（反向 KL） | p.96–103 |
| Darwin Gödel Machine | agent 修改自己的代码，并从存档中按表现和子代数量挑选父代继续进化 | p.107–109 |
| Autoresearch | 让 agent 在仓库里提出改动、跑实验、保留变好的、回滚变差的、记录发现 | p.112–115 |

## 详细笔记

### 1. 开场（p.1–6）

- p.1 封面：Optimization，主讲 Diyi Yang、Michael Ryan、John Yang。
- p.2 通知：下周一是嘉宾讲座；HW2 下周一发布；HW1 下周五截止，再下一周是中期报告。
- **p.3 小测验**：对 PaLM 2-L-IT 来说，三个数学题 prompt 哪个最好？“Let's think step by step.” 71.8%；“Take a deep breath and work on this problem step-by-step.” 80.2%；一句关于 “结合数值能力与清晰思考来快速准确地解出答案” 的指令 74.5%。答案是看起来最 “玄学” 的第二句，这些数字来自 OPRO 论文（p.25）。
- p.4：优化让我们通过数据和评测来表达意图、改进系统；本讲拆解常见的优化算法以及何时使用。
- p.5 学习目标。p.6 大纲：优化的前提（5 分钟）、上下文优化（25）、权重优化（25）、用 agent 做优化（10）、选哪种策略（10）。

### 2. 优化的前提（p.7–11）

- **p.8 三根支柱**：要优化一个 AI 系统，三样都要有：
  - 数据：训练数据、rollout、示范、人类反馈……
  - 系统或模型：语言模型、复合 AI 系统 / 工作流、agent 系统……
  - 评测与指标：通过率、精确匹配、LLM 评审、成本 / 延迟……
- **p.9 还需要上下文优化吗？** 模型随规模变强，似乎不必再折腾 prompt。课件的回答：优化适合做 **最后一公里** 适配——模型提供很好的通用解，一旦知道你的具体场景，就可以针对细节优化。
- **p.10 什么时候优化**：
  - 有适合你领域的数据和评测；
  - 示例和反馈能传达很难在 prompt 里完整写清的需求；
  - 有时合适的评测比文字更能表达意图，可以让系统去拟合评测；
  - 系统组件多而复杂，难以手工调。
- **p.11 好处**：更可靠（减少重复出现的错误、提高一致性）；领域适配；更低的成本和延迟（用更小的模型、更短的 prompt 或更少的工具调用保持质量）；从经验中学习（把成功轨迹和失败反馈变成持久的改进）；适应变化（模型、工具、需求变了可以重新调整）。

### 3. 上下文优化（p.12–69）

#### 3.1 Few-shot 优化（p.13–22）

- p.14 回顾 few-shot prompting：在任务描述之外给模型几个例子，不更新梯度（GPT-3 论文中的英译法例子）。
- **p.15–18 示例顺序**（Lu et al. 2022，*Fantastically Ordered Prompts*）：
  - 在训练集上尝试多种示例排列，看它们怎样改变模型在 “探测集” 上的预测；有意思的是，探测集的真实标签完全不用（p.15）。
  - **全局熵（GlobalE）**：看模型在整个探测集上预测的标签分布。分布均衡（熵高）的顺序更好；如果一种顺序让模型几乎全预测成同一个标签（熵低），说明它有偏（p.16）。
  - **局部熵（LocalE）**：看每条探测样本上预测概率分布的熵，在探测集上取平均（p.17）。
  - 结果：用探测集加熵指标挑出的顺序，接近 “在开发集上穷举所有顺序选最好” 的 oracle 准确率（p.18）。
  - ⚠ 不一致：p.15 和 p.18 的图表引用写的是 GPT-3 论文（arXiv 2005.14165），但图表来自 Lu et al.（[arXiv:2104.08786](https://arxiv.org/abs/2104.08786)）。
- **p.19–22 自举推理**：
  - CoT 很重要，但带标签的 few-shot 示例往往没有推理过程（p.19）。
  - **STaR**（Zelikman et al. 2022，p.20）：用拒绝采样挖掘推理轨迹——让模型生成推理和答案，答对的留下用于微调；答错的给出正确答案作提示，让模型 “合理化” 出一条推理。
  - **DSPy**（Khattab et al. 2023，p.21）：甚至不需要微调，只要拒绝采样出成功的推理——输入经模型产生推理和输出，指标高的保留、低的丢弃；然后在开发集上尝试不同组合，找出表现最好的 few-shot 示例集。
  - p.22：自举推理 / 输出再在训练集上随机搜索，可能比提供人工推理或标准答案更好（GSM8K 上的结果表）。

#### 3.2 反思式优化（p.23–68）

- **p.24–25 OPRO**（Yang et al. 2024，*Large Language Models as Optimizers*）：让 LLM 看到过去的指令和它们的得分（“元 prompt” 里按分数排列），再让它写一条新指令；评分器打分后加入历史，循环往复。它发现了 “Take a deep breath…” 这类有意思的策略：在 GSM8K 上，PaLM 2-L-IT 找到的这句达到 80.2%，而基线 “Let's think step by step.” 是 71.8%、空 prompt 是 34.0%（p.25）。
- **p.26–63 MIPROv2**（Opsahl-Ong et al. 2024），三步：①自举示例（如果程序是 CoT，则包括推理和输出）；②基于反思提议指令；③搜索指令和示例的组合。课件用一个鸢尾花分类的 LM 程序（输入花瓣、花萼的长宽，输出品种）逐步演示：
  - **自举 few-shot（p.27–34）**：把训练样本多次跑过程序，收集成功的轨迹作为示例。指标打分低就丢弃这条轨迹（p.32），打分高就保留（p.33）。p.34 是一条保留下来的示例：四个测量值、一段 “一步步推理” 的理由，答案是 setosa。
  - **有依据的指令提议（p.35–47）**：收集任务的若干信息交给提议 prompt 的 LM：
    1. **程序感知**（p.36–38）：把程序代码给 LM，让它总结程序要解决的任务——按花瓣和花萼尺寸把鸢尾花分成三个品种之一，靠语言模型推理得出。
    2. **数据感知**（p.39–40）：把数据样本给 LM，让它总结数据——三个类别在花瓣长宽上分布区分明显，花萼长宽趋势不那么清楚；还指出 species 字段和答案字段重复。
    3. **成功的自举轨迹**（p.41–43）：只用结果正确的轨迹（p.41 中一条把 setosa 测量值判成 versicolor 的轨迹被标为错误，另一条判对的被保留）。（补充）p.43 那条 “成功” 轨迹里的推理并不严谨（比如对 setosa 花瓣尺寸的描述不对、最后答案拼成了 virginia），这正说明自举只按最终指标筛选，不检查推理本身。
    4. **提示技巧**（p.44）：每次只随机给一条，例如 “大胆创新”“设定一个高风险场景”“给 LM 一个相关的人设”“保持清晰简洁”。
    - p.45–47：把程序摘要、数据摘要、已有指令、成功轨迹和技巧一起交给提议 LM，得到一批候选指令。例子里有的很朴素（给出测量值，预测品种并分步说明理由），有的加入了 “拯救濒危物种” 这样的高风险设定。
  - **搜索组合（p.48–63）**：对第一、二步得到的指令集和示例集，迭代地采样组合，用**贝叶斯代理模型**更新 “哪条指令、哪组示例好” 的信念（p.48）。每轮：按当前信念采样一组参数（如指令 1 + 示例集 2）→ 填进程序 → 从训练数据采一个小批次 → 在小批次上运行 → 根据结果更新信念；重复 num_batches 次，每隔几轮做一次全量评测（p.49–62）。
  - p.63 优化后的模块示例：原始指令 “根据花瓣和花萼尺寸（厘米）预测鸢尾花品种” 被替换成 “拯救濒危物种” 版本，并附带自举出的示例。
- **p.64 TextGrad**（Yuksekgonul et al. 2024）：让 LLM 反思输出可以怎样改进，把这种反馈沿系统中的 prompt 反向传播。课件的例子：一个推理题的 prompt 从 “一步步思考，最后一行按格式给出答案”（准确率 77.8%）被优化成要求先按统一格式列出每项及数量、直接从列表求和、检查相关性和歧义并复核计数（准确率 91.9%）。
- **p.65–68 GEPA**（Agrawal et al. 2026）：
  - p.65 流程图：维护候选池，按 Pareto 前沿筛选候选（每个任务实例上表现最好的候选都可能保留），对选中的候选做反思式 prompt 变异或系统感知的合并，在小批次上评估，有改进才加入候选池。
  - p.66–67 例子 **PAPILLON**（Siyan et al. 2025）：隐私保护的流水线，本地模型先把用户的私密查询改写成不泄露隐私的请求，交给强大的外部 API 模型，再由本地模型把外部回复和原始查询整合成最终回答。课件注明 p.66 展示的是 GEPA 论文里的基线 prompt（不是 PAPILLON 原论文的）：一个是 “根据私密的用户查询，为外部强 LLM 生成保护隐私的请求”，另一个是 “回答用户查询，可参考一条相关的外部请求及其回复”。p.67 是 GEPA 逐步进化出的 prompt 树，越往下指令越详细（加入任务理解、隐私策略、转换原则等）。
  - p.68 结果（GPT-4.1 Mini，六个任务总分）：基线 53.03，Trace（OptoPrime）56.30，MIPROv2 无示例 57.14，MIPROv2 58.67，TextGrad 59.14，GEPA 65.22（+12.19），GEPA+Merge 66.36（+13.33）；用 Qwen3-8B 优化、在 GPT-4.1 Mini 上评测的 GEPA 也有 62.03（+9.00）。
- **p.69 小结**：few-shot 优化——自举推理 / 输出并搜索有用的示例是很强的模式；反思式优化——跑任务、反思要改什么、写进 prompt 是很强的模式，按 Pareto 前沿的改进来进化 prompt 也有帮助。

### 4. 权重优化（p.70–104）

#### 4.1 监督微调（p.71–79）

- p.72 回顾交叉熵损失：对词表里每个 token，数据里的那个 token 目标为 1、其余为 0，乘上模型给出的对数概率。p.73 回顾指令微调（Flan 的多任务指令微调示意）。
- **p.74 Agent 的 SFT**：让教师在 agent 任务上 rollout；用教师完成的任务后训练学生；重点是任务和环境的多样性；学生学的是任务执行。p.75：也可以先用某种方式验证输出，再用拒绝采样只训练通过的轨迹。
- **OpenThoughts-Agent**（Raoof et al. 2026）：p.76 六阶段 SFT 数据流水线——源任务 → 混合任务 → 过滤任务 → 选教师生成 rollout → 过滤 rollout → 最终配方（后面的 Agent Data 讲次会详细讲）。p.77：用强教师的 rollout 微调确实有帮助，随数据规模增大，SWE-Bench Verified 和 Terminal-Bench 2.0 上的成绩持续提升。
- **FireAct**（Chen et al. 2023）：用 GPT-4 在多种任务（HotpotQA、StrategyQA、MMLU）上以多种推理模式（CoT、ReAct、Reflexion）生成轨迹，用来微调 Llama 2；推理时让模型自己选择推理方式（p.78）。p.79：Llama-2-13B 用 ReAct prompt 时 EM 为 21.2，FireAct 微调后 34.4（相对提升 62%），超过用 ReAct prompt 的 GPT-3.5（31.4）。

#### 4.2 强化学习（p.80–95）

- **p.81 Agent 的 RL**：让学生自己在 agent 任务上 rollout；成功完成任务就给奖励；重点是环境多样性和任务复杂度；**可验证性是关键**。p.82：外部奖励检查任务是否成功完成（例子里验证器给出 1）；每个任务在组内跑多次，多个组构成一个批次。
- **p.83–87 PPO**（图来自 DeepSeekMath）：
  - 流程：策略模型生成输出 → 奖励模型给整个输出一个奖励，参考模型给每个 token 算 KL → 得到每个 token 的奖励；价值模型给每个 token 估计价值 → 用广义优势估计（GAE）算出 “这个 token 比其他可能的 token 好多少”（p.84）。
  - 代价：①要在内存里放四个模型；②每步训练两个模型（策略和价值）；③有若干昂贵的逐 token 计算（p.85–87）。
- **p.88–93 GRPO**：
  - 对同一个问题生成一组输出，每个输出得到一个奖励，组内计算优势；KL 仍然按 token 算（p.88）。
  - 改进：①内存里只要三个模型，而且 “奖励模型” 不一定是模型（可以是验证器）；②每步只训练一个模型；③只有 KL 是逐 token 的，其余都是序列级（p.89–91）。
  - **优势**：对组内每个输出的奖励算 z 分数，即（奖励 − 组内均值）/ 组内标准差（p.92）。
  - **目标函数各部分**（p.93）：对数据集里的 prompt 和为它采样的一组输出取期望；先在 response 的 token 上平均，再在组内平均；新旧策略的概率比衡量 “这个 token 在新策略下的重要性”；裁剪防止在任何一个 token 上更新过猛；KL 项让策略不要偏离参考模型太远。
- **p.94 真实例子**：DeepSeek-R1 的训练流程图：V3 Base 直接用 RL（推理 prompt，准确率和格式奖励）得到 R1-Zero；从 R1-Zero 采样、过滤、改写出长 CoT 数据，对 V3 Base 做冷启动 SFT 得到 Dev-1；再做推理 RL（规则奖励加语言一致性）得到 Dev-2；从 Dev-2 采样推理数据、加上 V3 的非推理数据，再对 V3 Base 做 SFT 得到 Dev-3；最后在多样化 prompt 上做 RL（规则奖励加偏好奖励）得到 R1。p.95：在 MATH 任务上，GRPO 的准确率曲线高于两种设置的 PPO。（补充）这张图的出处标注是 DeepSeek-R1 论文（arXiv 2501.12948），图注写的是 “PPO 和 GRPO 在 MATH 任务上的表现”。

#### 4.3 On-policy 蒸馏（p.96–104）

- p.97 类比：在自己下过的棋局上接受指导，比看别人下的棋更有用。
- **p.98–99 三者对比**（以 “5 + (2 × 3) = ?” 为例）：

| 方法 | 采样 | 奖励信号 |
| --- | --- | --- |
| SFT | off-policy（教师的轨迹） | 密集（每个 token 都有目标） |
| RL | on-policy（学生自己的轨迹） | 稀疏（整条轨迹一个奖励） |
| On-policy 蒸馏 | on-policy | 密集（教师给学生的每个 token 打分） |

- **p.100 损失**：对从学生策略采样的 response 取期望，逐 token 计算学生对数概率减去教师对数概率（反向 KL）。p.101 是逐 token 打分的示例，教师对学生走偏的 token 给出明显的惩罚。
- p.102 真实例子：Qwen3 系列的后训练流程，旗舰模型经过四个阶段（长 CoT 冷启动、推理 RL、思考模式融合、通用 RL），轻量模型则从旗舰模型做强到弱蒸馏。
- **p.103 结果**（Qwen3 技术报告表 21，经 Thinking Machines 博客转引）：

| 方法 | AIME'24 | GPQA-Diamond | GPU 小时 |
| --- | --- | --- | --- |
| Off-policy 蒸馏 | 55.0% | 55.6% | 未报告 |
| + 强化学习 | 67.6% | 61.3% | 17,920 |
| + On-policy 蒸馏 | 74.4% | 63.3% | 1,800 |

  On-policy 蒸馏更高效，得到的模型也比 RL 更好。

- **p.104 小结表**：SFT 的轨迹来自收集的示范，学习信号是参考 token 和动作，目标是最大化示范行为的似然；RL 的轨迹由学生生成，学习信号是任务奖励，目标是最大化期望奖励；on-policy 蒸馏的轨迹由学生生成，学习信号是教师在学生前缀上的 token 概率，目标是最小化学生轨迹上与教师的差异。

### 5. 用 agent 做优化（p.105–116）

- **p.106–109 Darwin Gödel Machine**（Zhang et al. 2026）：
  - 维护一个 agent 存档；按表现成正比、按已有子代数量成反比的概率挑选父代；父代修改自己的代码，在基准上评估，合格的加入存档（p.107）。
  - p.108：存档树和 SWE-bench 分数随迭代上升的曲线，图上标注了一路上发现的改进，比如补丁非空校验与重试、按行查看文件、用字符串替换做更细粒度的编辑、上下文超限时自动总结、多次生成补丁并排序、参考历史生成补丁；最佳 agent 的 SWE-bench 分数从约 0.20 升到 0.50。
  - p.109：**自我改进**（由父代修改自己，而不是由一个固定的元 agent 修改）和**开放式探索**（会回到早先的父代，而不是总在最新版本上继续）都是关键，去掉任何一个效果都明显变差。
- **p.110–111 Meta-Harness**：让一个元 agent 看到**全部**过往经验（存进文件系统的代码、推理轨迹和分数），由它决定下一步改什么；提出 harness 代码 → 评估 → 把所有日志存回文件系统。随着时间推移，元 agent 能利用这些上下文为特定领域构建越来越好的 harness（TerminalBench-2 上的对比见 [L05](./lecture-05.md)）。
- **p.112–115 Autoresearch（优化任何东西）**：
  - 给 agent 仓库访问权限，让它构思、写改动、跑实验看是否变好；指标改善就在此基础上继续，否则回滚；记录发现（p.113，循环图出自 Cerebras 关于防止 autoresearch 循环作弊的博客）。
  - p.114 Karpathy 的 autoresearch prompt 摘要：在专用分支上运行，循环执行——看当前状态、改训练脚本、提交、跑实验并把输出重定向到日志、读取结果、崩溃就看日志修复、记录到结果文件、变好就保留提交、变差就回滚。
  - p.115：一次运行做了 83 个实验，保留了 15 个改进，验证指标阶梯式下降。
- **p.116 小结**：agent 是相当有能力的优化器；把它放进一个能记录结果、构思和执行的环境，几乎任何跑在软件上的东西都能优化得不错；**指标 / 评测成了最需要控制的部分**。

### 6. 选哪种策略（p.117–122）

- **p.118 BetterTogether**（Soylu et al. 2024）：有时最好的做法是先优化 prompt，再优化权重，然后再优化一次 prompt。
- **p.119 GEPA**：prompt 优化比 RL 的样本效率高得多（Qwen3 8B 上，GEPA 在 HotpotQA 用不到 7,000 次 rollout、在 IFBench 用不到 4,000 次 rollout，验证分数就明显高于 GRPO 跑到约 24,000 次 rollout 的结果）。
- **p.120 OpenThoughts-Agent**：权重优化更吃数据，但可以随着成千上万的样本持续提升。
- **p.121 选上下文优化的理由**：
  - 模型只能通过 API 访问，一些强模型不提供微调；
  - 需要频繁、快速地重新优化——上下文优化更快，基础设施更简单；
  - 环境交互昂贵——上下文优化样本效率更高。
- **p.122 选权重优化的理由**：
  - 上下文优化不起作用，尤其是小模型的指令遵循能力有时很弱；
  - 有能力强的教师、想要更便宜的模型——直接蒸馏进学生往往很有效；
  - 上下文越来越长——prompt 优化会让 prompt 越来越复杂，用权重优化可以避免上下文膨胀。

### 7. 总结（p.123–125）

- p.124 回顾五部分：优化的前提、上下文优化、权重优化、用 agent 做优化、选哪种策略。⚠ 不一致：p.123 的导航栏沿用了上一讲的五个板块名（SAS vs MAS、Orchestration……），与本讲不符，应为课件模板未更新。
- p.125：下周一嘉宾讲座（[L10](./lecture-10.md)）。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　MIPROv2 的三个阶段（p.26–63）

```mermaid
flowchart TB
    subgraph S1["① 自举示例"]
        TR["训练样本"] --> RUN["运行 LM 程序"]
        RUN --> MET{"指标高？"}
        MET -->|是| KEEP["保留为示例"]
        MET -->|否| DROP["丢弃"]
    end
    subgraph S2["② 有依据的指令提议"]
        G1["程序摘要"] --> PROP["提议 LM"]
        G2["数据摘要"] --> PROP
        KEEP --> PROP
        G4["随机提示技巧"] --> PROP
        PROP --> INS["候选指令集"]
    end
    subgraph S3["③ 贝叶斯搜索组合"]
        BEL["信念：指令 × 示例集"] --> SAM["采样一组组合"]
        SAM --> MB["在小批次上评估"]
        MB --> UPD["更新信念"]
        UPD --> BEL
    end
    KEEP --> BEL
    INS --> BEL
```

### 图 2　PPO 与 GRPO 的差别（p.84–93）

```mermaid
flowchart LR
    subgraph PPO["PPO：4 个模型，训练 2 个"]
        Q1["问题 q"] --> P1["策略模型"]
        P1 --> O1["一个输出 o"]
        O1 --> R1["奖励模型 + 参考模型 KL"]
        O1 --> V1["价值模型"]
        R1 --> GAE["GAE：逐 token 优势"]
        V1 --> GAE
    end
    subgraph GRPO["GRPO：3 个模型，训练 1 个"]
        Q2["问题 q"] --> P2["策略模型"]
        P2 --> OG["一组输出 o1…oG"]
        OG --> R2["奖励（可以是验证器）"]
        R2 --> Z["组内 z 分数 = 优势"]
    end
```

### 图 3　Autoresearch 循环（p.113–114）

```mermaid
flowchart LR
    CTX["读上下文 / 结果日志"] --> IDEA["提出改动"]
    IDEA --> COMMIT["提交并跑实验"]
    COMMIT --> CHK{"指标变好？"}
    CHK -->|是| ACC["保留提交"]
    CHK -->|否| REV["回滚"]
    ACC --> LOG["写入结果日志"]
    REV --> LOG
    LOG --> CTX
```

## 重点 / 易错点

1. **优化需要数据、系统、评测三者齐全**（p.8）；评测本身也在表达意图（p.10）。
2. **Few-shot 的顺序会影响结果**；Lu et al. 挑顺序时不使用探测集的真实标签（p.15）。
3. **DSPy 的自举只按最终指标筛选**，推理过程本身可能不严谨（p.43）。
4. **MIPROv2 = 自举示例 + 有依据的指令提议 + 贝叶斯搜索**；搜索在小批次上进行，定期全量评测（p.26、p.48–62）。
5. **GEPA 按 Pareto 前沿保留候选**，并且比 RL 样本效率高得多（p.65、p.119）。
6. **PPO 要 4 个模型、训 2 个；GRPO 要 3 个、训 1 个**，优势用组内 z 分数代替价值模型（p.85–92）。
7. **三种权重优化的区别在采样来源和奖励密度**：SFT off-policy 密集，RL on-policy 稀疏，on-policy 蒸馏 on-policy 密集（p.99）。
8. **On-policy 蒸馏在 Qwen3 上比 RL 更好且只用约十分之一的 GPU 小时**（p.103）。
9. **DGM 的两个关键是自我修改和开放式探索**（p.109）。
10. **让 agent 当优化器时，最关键的是控制指标和评测**，否则它会钻空子（p.113、p.116）。
11. **选择策略**：API 模型、需要快速迭代、交互昂贵时用上下文优化；小模型、要蒸馏、上下文过长时用权重优化；也可以交替使用（p.118–122）。

## 讨论与思考题

1. 对你的课程项目，三根支柱里哪一根最薄弱？先补哪一根？
2. p.3 的 “Take a deep breath” 在 PaLM 2-L-IT 上最好。你认为它在其他模型上也会最好吗？这说明了优化结果的什么性质？
3. MIPROv2 的提议 LM 会生成 “拯救濒危物种” 这类高风险设定。如果这样的指令在评测上更好，你会接受吗？有什么风险？
4. GEPA 用 Pareto 前沿而不是只保留平均分最高的候选。这样做在什么情况下特别有用？
5. GRPO 的 “奖励模型不一定是模型”。为你的 agent 任务设计一个可验证的奖励，它可能被怎样钻空子？
6. On-policy 蒸馏需要教师能对学生的 token 打分（要有教师的 logprob）。如果教师只能通过 API 访问，这个方法还能用吗？
7. Autoresearch 中 agent 可能 “作弊” 让指标变好（p.113 引用的博客就是讲这个）。你会怎样设计实验环境防止这种情况？
8. 按 p.121–122，你的项目更适合上下文优化还是权重优化？如果两者都用，按什么顺序？

## 延伸阅读与资源

**官方指定阅读**

- Agrawal et al. *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning*. ICLR (2026). [arXiv:2507.19457](https://arxiv.org/abs/2507.19457)
- Opsahl-Ong et al. *Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs*（MIPROv2）. EMNLP (2024). [arXiv:2406.11695](https://arxiv.org/abs/2406.11695)
- Shao et al. *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models*（GRPO）. arXiv (2024). [arXiv:2402.03300](https://arxiv.org/abs/2402.03300)

**课件中出现的其他来源**

- Lu et al. *Fantastically Ordered Prompts and Where to Find Them*（p.15–18）. [arXiv:2104.08786](https://arxiv.org/abs/2104.08786)
- Zelikman et al. *STaR: Bootstrapping Reasoning With Reasoning*（p.20）. [arXiv:2203.14465](https://arxiv.org/abs/2203.14465)
- Khattab et al. *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines*（p.21–22）. [arXiv:2310.03714](https://arxiv.org/abs/2310.03714)
- Yang et al. *Large Language Models as Optimizers*（OPRO，p.24–25）. [arXiv:2309.03409](https://arxiv.org/abs/2309.03409)
- Yuksekgonul et al. *TextGrad: Automatic "Differentiation" via Text*（p.64）. [arXiv:2406.07496](https://arxiv.org/abs/2406.07496)
- Siyan et al. *PAPILLON*（p.66）. [arXiv:2410.17127](https://arxiv.org/abs/2410.17127)
- Raoof et al. *OpenThoughts-Agent: Data Recipes for Agentic Models*（p.76–77、p.120）. [arXiv:2606.24855](https://arxiv.org/abs/2606.24855)
- Chen et al. *FireAct: Toward Language Agent Fine-tuning*（p.78–79）. [arXiv:2310.05915](https://arxiv.org/abs/2310.05915)
- DeepSeek-AI. *DeepSeek-R1*（p.94–95）. [arXiv:2501.12948](https://arxiv.org/abs/2501.12948)
- Thinking Machines. *On-Policy Distillation*（p.97–103）. [博客](https://thinkingmachines.ai/blog/on-policy-distillation/)
- Zhang et al. *Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents*（p.107–109）. [arXiv:2505.22954](https://arxiv.org/abs/2505.22954)
- Lee et al. *Meta-Harness: End-to-End Optimization of Model Harnesses*（p.110–111）. [arXiv:2603.28052](https://arxiv.org/abs/2603.28052)
- Karpathy. *autoresearch*（p.114–115）. [GitHub](https://github.com/karpathy/autoresearch)
- Soylu et al. *Fine-Tuning and Prompt Optimization: Two Great Steps that Work Better Together*（BetterTogether，p.118）. [EMNLP 2024](https://aclanthology.org/2024.emnlp-main.597.pdf)

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf) · [视频](https://youtu.be/e_m99aR7_3Q)

## 与项目的联系

- **对应作业**：HW1 下周五截止，HW2 下周一发布；再下一周是中期报告（p.2）。
- **对应课程项目**：中期报告前，先确认三根支柱是否齐全（有数据、有系统、有评测）。有了评测，就可以先用 DSPy / GEPA 这类上下文优化做快速迭代。
- **工程检查清单**：
  - 先固定评测和指标，并检查它们能不能被钻空子。
  - 从最便宜的方法开始：few-shot 自举 → 指令优化 → 反思式进化。
  - 记录每次优化的成本（rollout 次数、token、GPU 小时）。
  - 只有在上下文优化不够、或需要更便宜的模型时才考虑权重优化；优先考虑蒸馏。
  - 让 agent 当优化器时，保留完整日志，回滚失败的改动，并限制它能修改的范围。
- **与相邻讲次的接口**：[L05](./lecture-05.md) 的 GEPA、Meta-Harness 与 harness 优化；[L06](./lecture-06.md) 的 Reflexion；[L08](./lecture-08.md) 的多 agent；Terminal-Bench 嘉宾讲（[L10](./lecture-10.md)）；Agent Data 与训练（[L11](./lecture-11.md)、[L12](./lecture-12.md)）；评测（[L13](./lecture-13.md)）。
