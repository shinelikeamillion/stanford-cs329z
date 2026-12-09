---
title: "L18 Coding & Software Agents"
lecture: 18
date: "2026-11-30"
status: complete
theme: "Coding Agents & Proactive Agents"
speakers: "Diyi Yang、Michael Ryan、John Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture18.pdf"
video: "https://youtu.be/kx6314HoVPI"
tags:
  - coding-agents
  - harness
  - swe-bench
  - evaluation
---

# L18 Coding & Software Agents

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 84 页，页面上有印页码，与 PDF 页序一致；文中的 “p.N” 指 PDF 的页序。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：这一讲先把 “coding agent” 定义为 ReAct 的一个具体实例（环境是终端，动作空间是 bash 代码），再顺着时间线讲 “评测和 agent 设计怎样共同演化”：从符号式程序合成，到神经代码模型，再到 HumanEval（引入执行）、InterCode（交互）、SWE-bench（真实仓库），然后是 SWE-agent 提出 agent-computer interface（ACI）以及随后各种 scaffold 的百花齐放，最后回到评测的新方向（终端任务、训练模型、从零写代码库、网络安全、自己找 bug）。

**本讲结构（p.2）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 什么是 coding agent | ReAct 的特例；终端 + bash | p.3–11 |
| 机器写代码简史 | 编译器、程序合成、神经方法 | p.12–25 |
| 评测（上） | 三个观察：相似度不重要、编程是交互的、真实任务更难 | p.26–50 |
| agent | 从 RAG 基线到 SWE-agent，再到各种 scaffold | p.51–73 |
| 评测（下） | SWE-bench 后续、Terminal-Bench、训练模型、从零写、安全、找 bug | p.74–82 |
| 总结 | 评测和 agent 共同演化 | p.83–84 |

**读完你应该能回答**：

1. 课件怎样形式化定义 coding agent？它和 ReAct 的关系是什么？
2. 为什么代码相似度（如 CodeBLEU）不再是好指标？HumanEval 用什么代替？
3. InterCode 证明了什么？SWE-bench 为什么比 HumanEval 难？
4. 直接把 GPT-4 接到终端为什么不行？SWE-agent 的 ACI 做了哪些设计？
5. Agentless、SWE-search、mini-SWE-agent、live-SWE-agent 各自在 SWE-agent 的哪个设计选择上做了不同的赌注？
6. 评测与 agent 是怎样 “共同演化” 的？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| Coding agent | ReAct 的具体实例：环境是终端，动作空间是 bash 代码，每步看到标准输出和环境状态变化 | p.7–11 |
| 执行式评测 | 用单元测试执行结果判断对错，而不是和参考代码比文本相似度（HumanEval） | p.30–31 |
| InterCode | 把交互式编程做成 RL 环境：代码是动作，执行反馈是观察 | p.36–41 |
| SWE-bench | 把真实 GitHub 的 issue–PR 对变成任务；评测用隐藏的单元测试 | p.46–49 |
| 归纳合成 / 演绎合成 | 从输入输出例子求程序 vs 从形式规约一步步推出程序 | p.16–19 |
| ACI / harness / scaffold | 这几个词指同一件事：让 LM 与终端环境交互的接口 | p.57 |
| 级联失败 | 早先的错误动作留在历史里，导致后续连续出错；删去错误动作能改善 | p.60 |
| 工作流式 vs agent 式 | 流程由代码预先固定（RAG、Agentless）vs 由 LM 决定每一步（ReAct） | p.65、p.68 |
| mini-SWE-agent | 约 100 行、只用 bash 的 scaffold；模型足够强时不需要定制接口 | p.70 |
| live-SWE-agent | 在 mini-SWE-agent 上，让模型在运行中自己合成工具 | p.71 |
| 评测—agent 共同演化 | 更难的评测推动更好的 agent 和模型，又需要更难的评测 | p.75、p.84 |

## 详细笔记

### 1. 什么是 coding agent（p.3–11）

- p.4：到处都是 coding agent 的 “广告牌”：OpenHands、Claude Code、Codex、Cursor、Devin、Factory、Muse Code、Antigravity、GitHub Copilot、xAI Grok Code 等。
- p.5–6：回顾 ReAct（Yao et al.）：让 LM 通过 “行动–观察” 的循环与环境交互；CoALA（Sumers et al., 2023）把它放进认知架构的框架里。
- **p.7 的定义**：coding agent 是 ReAct 设置的一个具体实例，**环境是终端，动作空间是 bash 代码**（课件引用 SWE-agent 论文的图）。
- p.8：评测任务是能在终端里完成的事，比如修复一个 GitHub issue，或从零写一个代码库（“vibecoding”）。
- p.9–11：以 ProgramBench 的截图展示循环：agent 写代码，经 CLI 执行得到标准输出，代码也可能改变环境状态，然后重复。

### 2. 机器写代码简史（p.12–25）

- p.13：编程系统从符号式合成演进到神经代码生成。
- **1950s 编译器（p.14）**：常被视为第一类 “会写代码的机器”：输入高级语言程序，输出汇编（“自动编程”，例子是 Fortran 到汇编）。
- **1960s 程序合成（p.15）**：程序语言领域的子领域，最早尝试从规约自动生成程序。
- **归纳合成（p.16–18）**：“从例子编程”：给一组输入输出对，在程序空间里搜索出程序。
- **1980s 演绎合成（p.19）**：从形式规约（约束、不变式）出发，通过证明或保持正确性的改写一步步推导，因此 “构造即正确”。
- **2010s（p.20–21）**：开始把自然语言当作规约，论文讨论编程语言与自然语言并没有那么不同；方法也越来越神经化：训练模型去模仿程序（“程序归纳”）和编写程序（“程序合成”）。
- **2020s 前后（p.22–25）**：把早期语言模型（BERT、ELMo）的训练与评测方式搬到代码上：code2vec（2018）、NL2Bash（2018）、CodeBERT（2020）、CodeBLEU（2020）。

### 3. 评测（上）：三个观察（p.26–50）

p.27 的起点：已经有能建模和生成程序的神经方法（code2vec、CodeBERT 做嵌入；CodeXGLUE、CodeT5、PLBART 做自然语言到代码）；生成式方法一般用输出与参考程序的文本相似度评测，例如 CodeBLEU（对代码语义做了校准的 BLEU）。接下来是一连串把评测从 “简单程序的语义相似度” 推向 “GitHub 仓库的执行式评测” 的观察。

**观察 1：代码相似度其实不重要（p.28–33）**

- p.29：写出看上去很不同的代码可以实现同样的目的。
- p.30–31：**HumanEval** 引入执行式评测：任务是根据 docstring 生成独立的 Python 函数，用单元测试自动判断正确性，共 164 道原创题（课件摘录了论文的描述）。
- p.32：HumanEval 的题目是容易到中等难度的技术面试题。
- p.33：同一个任务，coding agent 不会每次都写同样的解，所以更不能比相似度。

**观察 2：编程是交互的（p.34–41）**

- p.34：人写代码是 “写 → 执行 → 修改” 的循环；也应该用多轮、带执行反馈的方式评测 LM。
- p.35：HumanEval、APPS（Hendrycks et al., 2021）、MBPP 都是函数补全式的任务。
- p.36–39：**InterCode** 的做法：不要求直接生成答案，而是把 ReAct 范式用到编程上，给 LM 一个终端环境去修正答案。论文摘录强调：当前基准大多是静态的 “指令到代码” 转换，容易传播错误，且生成的代码与最终执行环境脱节；InterCode 把交互式编程做成标准 RL 环境，代码为动作，执行反馈为观察。
- p.40–41：在 InterCode-Bash 的表里，给 “再试一次”（最多 10 次）的机会后，所有模型在所有设置上都比单轮好。

**观察 3：现有题目不能反映真实的软件工程（p.42–50）**

- p.43：HumanEval 反映的其实是 “面试” 阶段。
- p.44：真实代码库的特点：大量功能的 API、复杂的依赖关系、大量文档、很多维护者和更多用户。挑战包括：超长上下文；找到有 bug 的地方和要改的位置；理解函数关系；遵循代码结构与风格；不同方案有不同影响。
- p.45–48：分析开源开发的案例，提出：能不能把 **issue–PR 对** 转成编程任务？这就是 SWE-bench（Jimenez et al., 2023）：输入是 issue 文本和代码库快照，模型生成补丁，用单元测试评估（测试分为 PR 前后的 fail-to-pass 与 pass-to-pass 两类，见 [L15](./lecture-15.md)）。
- p.49：**模型在这个任务上非常吃力**。课件表中（SWE-bench 原论文）“解决率 / 补丁可应用率” 为：Claude 3 Opus 3.79 / 46.56；Claude 2 1.97 / 43.07；ChatGPT-3.5 0.17 / 26.33；GPT-4-turbo 1.31 / 26.90；SWE-Llama 7b 0.70 / 51.74；SWE-Llama 13b 0.70 / 53.62（单位 %）。图里还显示输入越长，Claude 2 的表现越差。
- p.50 小结：2020 年——模型从自然语言提示直接生成程序，用输出与参考的语义相似度评测；2024 年——模型在终端环境里写和开发解决方案，用隐藏的单元测试评测。

### 4. agent：scaffold 的设计与演化（p.51–73）

- p.52：模型表现很大程度上取决于它**怎样接触环境**；于是问题变成：能否设计 scaffold 中间件来提升表现？
- **p.53 SWE-bench 的最初基线**：基于 RAG：给定 issue，用稀疏检索器找出相关文件，让模型改选定的文件。课件还介绍了微调出的 SWE-Llama（7b / 13b，由 CodeLlama-Python 做 LoRA 微调，序列最长 30K token，训练集 SWE-bench-train 有 37 个仓库、约 19000 个 issue–PR 对）。
- **p.54 为什么不能直接把 GPT-4 接到终端**：最简单的做法是 LM 给 bash 动作、标准输出回给 LM，但 LM 很难理解原始终端输出；人依靠 bash、VSCode、vim 之类的工具，LM 却用不好它们。
- **p.55 LM 与人类用户的区别**：LM 以离散步骤与环境交互；对噪声输入敏感；不能依赖 GUI 或视觉信息；但它们同样能从人类所用的很多功能中受益。
- **p.56–57 SWE-agent**：把 InterCode 的 ReAct 循环用到 SWE-bench 上。核心是 **Agent-Computer Interface（ACI）**：给 LM 友好的命令（浏览仓库、搜索文件、查看文件、编辑）和友好的环境反馈。课件说明 “ACI”“harness”“scaffold”“agent” 这几个词指同一件事。
- p.58–59：为什么朴素的 InterCode（给 bash 得到标准输出）不行？课件以同一个 issue 对比三种做法：
  - 只用 bash：用 ls、cd 一层层找文件，失败模式是反复 ls + cd，或者 grep、find 返回数量极大的结果；
  - 搜索 V1：`search_all` 返回很长的结果列表，agent 要不停地 next / prev，直到搜完所有结果；
  - 搜索 V2（“以 LM 为中心” 的搜索）：一次输出显示所有结果；结果太多时告诉 agent 重试。
  这说明工具输出的形式决定 LM 能不能用。
- **p.60 级联失败与上下文管理**：Claude 3 Opus、GPT-4 Turbo 常出现连锁错误；早期探索把错误动作从历史里移除，观察到模型表现变好。
- p.61–62：提升幅度与 InterCode 的提升相呼应。课件展示 SWE-agent 论文的消融（SWE-bench Lite，%，默认设置为 18.0）：
  - 编辑器：无 lint 的编辑动作 15.0、有 lint（默认）18.0、不提供 edit 10.3；
  - 搜索：摘要式（默认）18.0、迭代式 12.0、无搜索 15.7；
  - 文件查看：30 行 14.3、100 行（默认）18.0、整文件 12.7；
  - 上下文：最近 5 次观察（默认）18.0、完整历史 15.0、无示范 16.3。
- p.63：分析 agent 轨迹能发现模型行为的有趣规律（课件展示了 SWE-agent 各动作的使用频率和失败模式分布）。
- p.64–65：2024 年起 scaffold 创新爆发，表现更好、成本更低、工具更先进。2024 到 2025 年初，研究者同时追求 agent 式和工作流式；**到 2025 年中，基本所有 AI 编程系统都是 agent 式的**。
- **各种 scaffold（p.66–71）**：
  - AutoCodeRover（Zhang et al., 2024）：仍偏 RAG，但把搜索约束得很紧；
  - OpenHands（Wang et al., 2024）：类似 SWE-agent，但对更宽的工具集做了系统研究，评测更广；提出 “coding agent = 通用 agent？”；
  - Agentless（Xia et al., 2024）：SWE-agent 让模型决定每一步，Agentless 完全去掉决策（定位 → 修复 → 验证），成本低很多却仍有竞争力；
  - SWE-Search（Antoniades et al., 2024）：SWE-agent 只走一条轨迹，SWE-Search 用树搜索探索多条并从死路回溯，用更多测试时计算换更好结果；
  - mini-SWE-agent（Lieret et al., 2025）：SWE-agent 认为 LM 需要定制接口，mini-SWE-agent 表明模型足够强后，只要约 100 行、只用 bash 的 scaffold 就够了——“回到了 InterCode”；
  - live-SWE-agent（Xia et al., 2025）：建在 mini-SWE-agent 之上，模型可以在运行中自己合成工具。
- p.72：2024 年至今，SWE-bench 的提升与模型能力的提升相关，出现了专门做强 scaffold 的公司。
- **p.73 小结**：2024 年的 agent 系统仍偏工作流（RAG）；2025 年的系统以 ReAct 为主，LM 掌握方向盘；模型越强，越不需要 “保姆式” 的提示和工具；scaffold 创新与在这些 scaffold 上训练的模型共同演化，最终得到能适应多种 scaffold 的高性能模型。

### 5. 评测（下）（p.74–82）

- **p.75 评测与模型能力共生**：（1）评测找出现有模型做不好的真实困难任务；（2）按这些评测的样子大规模创建带环境的任务；（3）在这些任务上后训练 LM；（4）重复。评测总是在覆盖我们还没追踪到的软件任务。
- p.77：SWE-bench 的后续在语言、仓库和功能覆盖上做了扩展。课件截图里能看到：OpenAI 的 SWE-bench Verified（人工验证的子集）、SWE-Bench Pro、Multi-SWE-bench、SWE-PolyBench、SWE-bench Multimodal、SWE-bench Multilingual、SWE-bench Science、SWE-bench Goes Live、SWE-rebench 等。
- p.78：**Terminal-Bench**：不局限于改 GitHub 仓库，而是 “任务大杂烩” 式评测：70–100 个人工精选并审核的任务（见 [L10](./lecture-10.md)）。
- p.79：**MLE-bench、PaperBench、PostTrainBench**：考察模型训练模型的能力（Chan et al. 2024；Starace et al. 2025；Rank et al. 2026）。
- p.80：**Commit0、NL2Repo、ProgramBench**：测试从零写一个代码库。
- p.81：**CyBench、CyberGym**：网络安全任务，比如夺旗（CTF）。
- p.82：**SWE-sweep、SWEeper-bench**：把 “找到要修的 bug” 的负担也交给模型。

### 6. 总结（p.83–84）

早期自动编程是符号式的；早期神经方法深受 2010 年代中期语言模型研究的影响；HumanEval 把执行引入为核心评测原则；InterCode、SWE-bench 系列和 SWE-agent 引入了 agent 式编程；评测与 agent 共生演化（更难的评测 ⇒ 更好的 agent 与模型 ⇒ 需要更难的评测）；Terminal-Bench 系列、DeepSWE、ProgramBench、SWE-sweep 是推动前沿的最新评测。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　coding agent 的循环（p.7–11）

```mermaid
flowchart LR
    LM["LM（agent）"] -->|"bash 命令 / ACI 命令"| T["终端 + 文件系统"]
    T -->|"标准输出 / 环境反馈"| LM
    T -.->|"代码可改变环境状态"| T
```

### 图 2　评测的演化（p.27–50）

```mermaid
flowchart LR
    A["2020：生成函数<br/>文本相似度（CodeBLEU）"] --> B["HumanEval：单元测试执行"]
    B --> C["InterCode：终端里多轮修正"]
    C --> D["SWE-bench：真实 issue–PR<br/>隐藏单元测试"]
    D --> E["2024：终端环境中开发解决方案"]
```

### 图 3　scaffold 的几种取舍（p.53–71）

```mermaid
flowchart TB
    S["SWE-agent<br/>LM 逐步决定 + 定制 ACI"] --> G["Agentless<br/>去掉决策：定位→修复→验证"]
    S --> W["SWE-Search<br/>多条轨迹 + 树搜索"]
    S --> M["mini-SWE-agent<br/>约 100 行，仅 bash"]
    M --> L["live-SWE-agent<br/>运行中自己合成工具"]
    R["RAG 基线（SWE-Llama）"] --> A["AutoCodeRover<br/>RAG + 受限搜索"]
```

## 重点 / 易错点

1. **coding agent 不是新物种**：它是 ReAct 在终端环境、bash 动作空间下的特例（p.7）。
2. **执行替代相似度**：同样的功能可以写成很不同的代码，所以用测试判断（p.29–31）。
3. **HumanEval 只是 “面试题”**，真实软件工程要处理长上下文、定位、依赖、风格（p.43–44）。
4. **ACI、harness、scaffold、agent 是同一件事的不同叫法**（p.57）。
5. **工具输出的形式决定 LM 能否使用**：同样是搜索，返回内容的形式不同，结果差别很大（p.58–59、p.62）。
6. **错误留在历史里会级联**：管理上下文能改善（p.60）。
7. **工作流与 agent 不是对立的终点**：Agentless 去掉决策仍有竞争力，mini-SWE-agent 说明强模型只需最简接口（p.68、p.70）。
8. **scaffold 与模型共同演化**：模型在 scaffold 上训练，scaffold 又随模型变强而简化（p.73）。
9. **评测与训练数据是同一条流水线**：评测找难题，按其样子造环境，再后训练（p.75）。

### ⚠ 不一致与核对

- 我用 arXiv 元数据抽查了课件引用的论文：SWE-agent（2405.15793）、OpenHands（2407.16741）、Agentless（2407.01489）、SWE-Search（2410.20285）、live-SWE-agent（2511.13646）、AutoCodeRover（2404.05427）、InterCode（2306.14898）、SWE-bench（2310.06770）、CoALA（2309.02427）、MLE-bench（2410.07095）、PaperBench（2504.01848）、CodeBERT（2002.08155）、CodeBLEU（2009.10297）的标题与年份均和课件一致。
- ⚠ p.81 的 CyBench 标注为 “Zhang et al., 2025”：arXiv 首次发布是 2024 年 8 月（2408.08926），2025 年应是会议发表年份（我没有核对会议信息）。
- p.9–11 的 ProgramBench 标注 “Yang 2026”，p.79 的 PostTrainBench 标注 “Rank et al. 2026”，我无法在 arXiv 上快速核对，按课件抄录。
- （补充）mini-SWE-agent 没有对应论文，只有项目页和代码库；课件 p.70 的 “约 100 行” 为课件说法。
- （补充）p.4 和 p.72 的产品名单与公司情况随时间变化，只代表课件制作时的情况。

## 讨论与思考题

1. 你的项目 agent 的 “ACI” 是什么？有哪些命令输出需要精简或重新设计？
2. mini-SWE-agent 说强模型只需 bash。你的任务里，定制工具带来的收益 vs 维护成本怎样权衡？
3. Agentless 去掉了决策、SWE-Search 增加了搜索。什么样的任务更适合哪一种？
4. 如果让模型自己合成工具（live-SWE-agent），会带来哪些新的安全和评测问题？可以联系 [L17](./lecture-17.md)。
5. 从零写代码库的评测（Commit0、ProgramBench）与修 issue 的评测，各自会漏掉哪些能力？
6. “评测 → 造环境 → 后训练” 的循环有什么过拟合风险？（见 [L11](./lecture-11.md) 的 harness 过拟合）

## 延伸阅读与资源

**官方阅读材料**

- [Yang et al. “SWE-agent.” NeurIPS (2024)](https://arxiv.org/abs/2405.15793)
- [Wang et al. “OpenHands.” ICLR (2025)](https://arxiv.org/abs/2407.16741)
- [Anthropic. “Claude Code: Best Practices for Agentic Coding.” (2025)（补充）](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Young. “Effective Harnesses for Long-Running Agents.” Anthropic (2025)（补充）](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

**课件中引用的其他来源**

- Yao et al. *ReAct*. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)（p.5）
- Sumers et al. *Cognitive Architectures for Language Agents (CoALA)*. [arXiv:2309.02427](https://arxiv.org/abs/2309.02427)（p.6）
- Jimenez et al. *SWE-bench*. [arXiv:2310.06770](https://arxiv.org/abs/2310.06770)（p.8、p.46–49、p.53）
- Yang et al. *InterCode*（课件标 “Yang et al.”，p.36–41）. [arXiv:2306.14898](https://arxiv.org/abs/2306.14898)
- Feng et al. *CodeBERT*. [arXiv:2002.08155](https://arxiv.org/abs/2002.08155)（p.24）
- Ren et al. *CodeBLEU*. [arXiv:2009.10297](https://arxiv.org/abs/2009.10297)（p.25）
- Chen et al. *Evaluating Large Language Models Trained on Code (HumanEval)*. [arXiv:2107.03374](https://arxiv.org/abs/2107.03374)（p.30–32）
- Zhang et al. *AutoCodeRover*. [arXiv:2404.05427](https://arxiv.org/abs/2404.05427)（p.66）
- Xia et al. *Agentless*. [arXiv:2407.01489](https://arxiv.org/abs/2407.01489)（p.68）
- Antoniades et al. *SWE-Search*. [arXiv:2410.20285](https://arxiv.org/abs/2410.20285)（p.69）
- Xia et al. *Live-SWE-agent*. [arXiv:2511.13646](https://arxiv.org/abs/2511.13646)（p.71）
- Chan et al. *MLE-bench*. [arXiv:2410.07095](https://arxiv.org/abs/2410.07095)（p.79）
- Starace et al. *PaperBench*. [arXiv:2504.01848](https://arxiv.org/abs/2504.01848)（p.79）
- Zhang et al. *Cybench*. [arXiv:2408.08926](https://arxiv.org/abs/2408.08926)（p.81）
- Wang et al. *CyberGym*. [arXiv:2506.02548](https://arxiv.org/abs/2506.02548)（p.81）

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf) · [视频](https://youtu.be/kx6314HoVPI)

## 与项目的联系

- **对应课程项目**：如果项目做编程 agent，报告里要写清 scaffold（命令集、输出格式、上下文管理）、评测任务和验证方式，并做至少一项消融（如换编辑器或搜索输出的形式）。
- **工程检查清单**：
  - 工具输出要精简、可读；超长输出做摘要或分页。
  - 编辑后自动做语法检查（lint），失败时给明确反馈。
  - 控制历史长度，必要时移除错误动作，防止级联失败。
  - 先试最简 scaffold（只用 bash）作基线，再决定是否加定制工具。
  - 用隐藏的单元测试判断结果，不要比较代码文本相似度。
  - 记录轨迹，分析失败模式（见 [L13](./lecture-13.md)、[L15](./lecture-15.md)）。
- **与相邻讲次的接口**：[L01](./lecture-01.md) 的 ReAct；[L10](./lecture-10.md) 的 Terminal-Bench 与验证器；[L11](./lecture-11.md) 的轨迹与环境数据；[L16](./lecture-16.md) 的 SWE-bench 嘉宾讲；[L17](./lecture-17.md) 的安全；[L19](./lecture-19.md) 的个人 agent。
