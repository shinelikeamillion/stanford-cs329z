---
title: "L03 Retrieval-Augmented Generation (RAG)"
lecture: 3
date: "2026-09-30"
status: complete
theme: "Building Blocks"
speakers: "Diyi Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture03.pdf"
video: "https://youtu.be/psLc-46GqY0"
tags:
  - rag
  - retrieval
  - indexing
  - chunking
  - reranking
  - agentic-rag
---

# L03 Retrieval-Augmented Generation (RAG)

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 63 页（部分页面没有印页码；从 PDF 第 21 页起，右下角印的页码比 PDF 页序大 1，最后一页印的是 64），文中的 “p.N” 指 PDF 的页序，即在 PDF 阅读器里跳转用的页码。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：不要让模型把所有知识都记在参数里，而是先检索出相关材料，再让模型据此作答；这一讲把这条流水线拆开讲：索引（怎么切块、怎么给块补上下文、怎么建树 / 建图、怎么做向量检索）、检索器（BM25、DPR、混合检索、重排、ColBERT），然后讲把检索放进 agent 循环的 agentic RAG（Self-RAG、CRAG、Search-R1），最后列出 RAG 在检索侧、阅读侧、循环侧的常见失败。开场还用几页介绍了课程项目。

**学习目标（p.9）**：弄清楚 RAG 流水线是怎么搭起来的、在哪里会断，索引里该放什么，以及怎么去搜。

**本讲结构（p.3，课件在 p.9、p.15、p.22、p.39、p.55、p.62 用同一条导航栏重复）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 课程事务与项目总览 | 通知；课程项目的目标、选题、团队与建议 | p.2–8 |
| Why RAG | 答疑排队的例子；检索弥补 LM 的不足；retriever–reader；RAG 原论文图 | p.9–14 |
| The RAG pipeline | RAG 的概率形式、RAG-Sequence / RAG-Token、联合训练、DPR、BART、结果、Naive / Advanced / Modular RAG | p.15–21 |
| Indexing | 嵌入类型、切块、contextual retrieval、late chunking、RAPTOR、GraphRAG、向量检索与 HNSW | p.22–38 |
| Retrieval | BM25、DPR、检索指标、DPR vs BM25、混合检索与 RRF、cross-encoder 重排、ColBERT、快慢对比 | p.39–54 |
| Agentic RAG | 检索成为 agent 的动作；Self-RAG、CRAG、Search-R1 | p.55–61 |
| Failure modes | 检索侧、阅读侧、循环侧的问题 | p.62–63 |

**读完你应该能回答**：

1. 检索能弥补 LM 的哪些不足？retriever–reader 和 RAG 各自是什么结构？
2. 切块为什么是检索的基本单位？固定长度、重叠、按结构切、补上下文各解决什么问题？
3. contextual retrieval、late chunking、RAPTOR、GraphRAG 分别在什么情况下有用？
4. BM25 和 DPR 各自擅长什么、在哪里失败？为什么要做混合检索，RRF 怎么融合？
5. bi-encoder、cross-encoder、late interaction 的区别是什么？为什么 cross-encoder 只适合重排？
6. agentic RAG 多出了哪三个决策？Self-RAG、CRAG、Search-R1 分别怎么处理？
7. RAG 的失败分哪三类，agent 循环里哪类最危险？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| Retriever–reader | 检索器从大文档集合里取出 top-K 段落，阅读器在这些段落上做阅读理解并给出答案 | p.12–13 |
| RAG（Lewis et al.） | 检索器 p(z\|x) 与生成器 p(y\|x, z) 组成的模型，对检索到的段落做边缘化 | p.14–17 |
| RAG-Sequence / RAG-Token | 整段答案只用一篇检索文档 / 答案的每个 token 都可以换一篇检索文档 | p.16 |
| Naive / Advanced / Modular RAG | 索引→检索→生成的直线流程；加检索前、检索后处理；把路由、改写、重排、记忆等模块自由组合 | p.21 |
| Embedding | 把词、token、块、图节点等映射成固定维度向量，用余弦或内积比较 | p.23 |
| Chunking | 把长文档切成检索的基本单位；大小、重叠、结构边界都很关键 | p.24–25 |
| Contextual retrieval | 嵌入前用 LLM 给每个块写一句定位上下文，再配混合检索 | p.26–29 |
| Late chunking | 先用长上下文编码器编码整篇文档，再按每个块的跨度做平均池化 | p.30–31 |
| RAPTOR | 自下而上 “嵌入 → 聚类 → 摘要” 建树，检索时跨层级取节点 | p.32–33 |
| GraphRAG | 用 LLM 从文档中抽取实体与关系建图，按社区生成摘要，回答全局性问题 | p.34–35 |
| ANN / HNSW | 近似最近邻：牺牲一点召回换速度；HNSW 是多层邻近图，约 log N 跳 | p.36–38 |
| BM25 | 基于词重叠的稀疏检索，词越稀有、在文档中出现越多，分数越高，但有饱和与长度归一化 | p.41–42 |
| DPR | 两个 BERT 编码器分别编码问题和段落，用内积打分 | p.18、p.43–44 |
| Hit@k / Failed@k / nDCG@k / MRR@k / Recall@k | 评价检索器的指标：是否命中、是否漏掉、排序质量、首个相关结果的位置、找回的比例 | p.45–46 |
| Hybrid search / RRF | 同时跑稀疏与稠密检索，按名次融合（RRF，k = 60） | p.49 |
| Bi-encoder / cross-encoder | 问题和段落分开编码、可预计算 / 拼接后一起编码、全注意力交互 | p.50 |
| Late interaction（ColBERT） | 每个 token 保留一个向量，只在打分时用 MaxSim 交互 | p.51–53 |
| Agentic RAG | 把检索当作 agent 循环里的一个动作，由 agent 决定是否检索、检索什么、何时停 | p.56 |
| Self-RAG / CRAG / Search-R1 | 学习何时检索并自我评判 / 用批评器给检索结果分级并触发不同动作 / 用 RL 学多轮搜索策略 | p.57–61 |
| Failure modes | 检索侧（召回上限、过期索引、权限泄漏）、阅读侧（lost in the middle、干扰、证据冲突）、循环侧（错误累积、无停止条件、prompt injection） | p.63 |

## 详细笔记

### 1. 开场通知与课程项目总览（p.1–8）

**1.1 封面与通知（p.1–2）**

- p.1 封面标题是 “RAG + Agents”，主讲 Diyi Yang。
- p.2 通知：候补名单与旁听（audit）；算力（见 Canvas / 邮件）；office hours 是混合形式（一半 Zoom、一半线下）；**作业 1 于 10 月 5 日发布**；**项目提案 10 月 9 日截止**。

**1.2 课程项目（p.4–8）**

- p.4 用五个问题帮你选题：
  1. 你的 agent 完成什么任务？
  2. 背后的研究问题是什么？
  3. 需要哪些数据或 API？
  4. 用哪些框架？
  5. 怎么评测？
- p.5：
  - **目标**：设计、构建并评测一个你自己的 agentic 系统。
  - **范围**：构建 agent（检索、工具使用、记忆、多 agent 系统、优化），或研究 agent 需要的数据，或评测 agent、让 agent 更安全。
  - **严格评测**：
    - 只成功一次的 demo 不会得高分。
    - **尽早定义**：任务是什么、数据从哪来、什么算成功。
    - **度量**：代码评分器、LLM-as-judge、人工评分，或混合使用。
    - **报告**：多个任务、基线，以及 agent 在哪里失败、为什么失败。
- p.6 示例选题，分两栏：
  - 研究题目：从成本、延迟、安全角度评测 agent；适应新工具、API 或 UI；对 prompt injection 和工具错误的鲁棒性；agent 为什么误用工具；用少量数据学习工具使用；解释 agent 行为；长尾与长程的边缘情况；人–agent / agent–agent 协作；多 agent 系统、记忆、规划、监督、reward hacking。
  - 示例想法：把课程大纲里的截止日期写进日历的大纲阅读器；下学期的选课优化器；论文发现与总结 agent；校园活动聚合与推荐；针对某个代码库、框架或语言的专用 coding agent；对现有 agent 做严格评测并暴露它的失败模式。
- p.7 团队与注意事项：
  - 建议 1–3 人，团队成员之间要清楚分工。
  - 需要帮助就联系课程组，也可以和身边同学交流或用 Ed Discussion。
  - 考虑数据、agent 框架、算力、评测是否可得。
  - 更多示例项目想法会在当周晚些时候公布。
- p.8 成功项目的建议：尽早开始、每周推进，不要最后赶工；**先拿到数据**；有清晰、定义良好的研究问题（有创意的更好）；**结果应该教会我们一些东西**；把结果呈现和可视化好；来 office hours 和课程组聊。

### 2. 为什么要检索（p.9–14）

**2.1 一个例子（p.10）**

问题：“这周哪一场 office hour 人最少？”

| | 回答 |
| --- | --- |
| 只用 LLM | 建议周三下午，理由是周中一般最安静：听起来合理，但没有依据 |
| LLM + 检索 | 检索到过去三周的排队记录：周二 16:00 平均 14 人在等，周四 9:00 平均 3 人；于是回答 “周四 9 点，前面大约 3 个同学” |

**2.2 检索弥补 LM 的不足（p.11）**

- 与其让 LM 记住一切，不如**在需要的时候（just-in-time）**把相关、有用的内容提供给它。检索是找到这类信息的常用机制。
- 两个好处：
  - **动态**：往检索系统里更新或新增文档很容易。
  - **可解释**：LM 可以给出指向检索文档的引用，方便人去核实它的生成。
- 课件的示意图：问题 → Retriever（在文本集合里找）→ 带引用 [1] 的相关段落 → Reader → 带引用的答案。

**2.3 开放域问答里的检索（p.12–13）**

- p.12 以 DrQA（Chen et al., 2017，*Reading Wikipedia to Answer Open-domain Questions*）为例：问题 “1933 年华沙有多少居民说波兰语？” → Document Retriever 从 Wikipedia 取文档 → Document Reader → 答案 833,500。
- p.13 形式化 **retriever–reader 框架**：
  - 输入：大规模文档集合 𝒟 = {D₁, D₂, …, D_N} 和问题 Q；输出：答案字符串 A。
  - Retriever：f(𝒟, Q) → P₁, …, P_K，K 预先设定（例如 100）。
  - Reader：g(Q, {P₁, …, P_K}) → A，课件强调这就是一个**阅读理解问题**。
  - 这里的检索器是标准的 TF-IDF 稀疏信息检索模型（固定模块）；阅读器是神经阅读理解模型，可以在 SQuAD 等弱监督 QA 数据集上训练，也可以直接用零样本 LLM（如 ChatGPT）。

**2.4 RAG 原论文的结构图（p.14）**

- 图来自 Lewis et al.：Query Encoder q 把问题编码成 q(x)，通过 MIPS 在 Document Index 里找文档 z；检索器 p_η 是 **non-parametric**（知识存在外部索引里），生成器 p_θ 是 **parametric**（知识在权重里）。两者合起来，经过 marginalize（边缘化）得到输出。图上画了端到端的反向传播，穿过 q 和 p_θ。
- 图左侧列出几类输入（问题、事实核查陈述、Jeopardy 式出题），右侧是对应输出。
- 课件还提到 REALM、DPR 等相关工作。
- ⚠ **不一致**：课件把 RAG 论文标为 “Lewis et al., 2021”，而仓库与官方日程里的阅读材料写的是 NeurIPS (2020)（arXiv 2005.11401 于 2020 年 5 月提交，注明被 NeurIPS 2020 接收）。

### 3. RAG 流水线（p.15–21）

**3.1 概率形式（p.16–17）**

- 两个部件：
  - **检索器 p(z|x)**：对问题 x 返回 top-K 段落。
  - **生成器 p(y|x, z)**：在给定问题 x 和检索段落 z 的条件下，逐 token 写出答案。
- 答案的概率近似为对 top-K 段落求和：p(y|x) ≈ Σ_{z ∈ top-K} p(z|x) · p(y|x, z)。课件的旁注：按检索器认为该段落有多可能，给它对应的答案加权。
- 两种边缘化方式：
  - **RAG-Sequence**：选定一篇段落，用它生成整段答案。
  - **RAG-Token**：答案的每个 token 都可以重新选一篇段落。
- p.17：**联合训练**检索器和生成器，最小化负的边缘对数似然 Σ_j −log p(y_j|x_j)。

**3.2 检索器：DPR（p.18）**

- p(z|x) ∝ exp(d(z)ᵀ q(x))，其中 d(z) = BERT_d(z)，q(x) = BERT_q(x)：段落和问题各用一个 BERT 编码成向量，用内积衡量相似度。
- top-k 就是得分最高的 k 篇段落，用**最大内积搜索（MIPS）**求解。

**3.3 生成器：BART（p.19）**

- 生成器可以用任意 encoder-decoder。
- 用 BART 生成时，把问题 x 和段落 z **拼接**起来作为输入。

**3.4 开放域问答上的结果（p.20）**

左表是四个开放域 QA 数据集上的 Exact Match：Natural Questions（NQ）、TriviaQA（TQA）、WebQuestions（WQ）、CuratedTrec（CT）。

| 类别 | 模型 | NQ | TQA | WQ | CT |
| --- | --- | --- | --- | --- | --- |
| Closed Book | T5-11B | 34.5 | − / 50.1 | 37.4 | − |
| Closed Book | T5-11B + SSM | 36.6 | − / 60.5 | 44.7 | − |
| Open Book | REALM | 40.4 | − | 40.7 | 46.8 |
| Open Book | DPR | 41.5 | 57.9 / − | 41.1 | 50.6 |
| | RAG-Token | 44.1 | 55.2 / 66.1 | **45.5** | 50.0 |
| | RAG-Seq. | **44.5** | 56.8 / **68.0** | 45.2 | **52.2** |

- TriviaQA 一列有两个数字（用 “/” 分隔），课件这里没有解释。
- 右表是 Jeopardy 出题任务的人工评价：

| 评价 | 事实性（Factuality） | 具体性（Specificity） |
| --- | --- | --- |
| BART 更好 | 7.1% | 16.8% |
| RAG 更好 | 42.7% | 37.4% |
| 都好 | 11.7% | 11.8% |
| 都差 | 17.7% | 6.9% |
| 无多数意见 | 20.8% | 20.1% |

- 读法：在这些 QA 数据集上，RAG 的两个版本大多高于闭卷的 T5 和开放卷的 REALM / DPR；人工评价里认为 RAG 更有事实性、更具体的比例明显高于 BART。

**3.5 RAG 的不同变体（p.21，Gao et al., 2024）**

- **Naive RAG**：用户问题与文档（先索引）→ 检索 → 拼进 prompt → 冻结的 LLM → 输出。一条直线。
- **Advanced RAG**：在检索前加 **pre-retrieval**（查询路由、查询改写、查询扩展），在检索后加 **post-retrieval**（重排、摘要、融合），其余同 Naive RAG。
- **Modular RAG**：把模块（路由、检索、改写、读取、重排、搜索、预测、演示、记忆、融合等）按需组合。课件列出几种模式：
  - Naive RAG：Retrieve → Read。
  - Advanced RAG：Rewrite → Retrieve → Rerank → Read。
  - DSP（Khattab et al., 2022）：Demonstrate → Search → Predict。
  - ITER-RETGEN（Shao et al., 2023）：Retrieve → Read → Retrieve → Read，检索与生成交替。

### 4. 索引：嵌入、切块与索引结构（p.22–38）

**4.1 什么造就好的检索器：嵌入（p.23）**

| 类型 | 例子 | 一个向量覆盖 |
| --- | --- | --- |
| 静态词向量 | word2vec、GloVe | 一个词型（word type） |
| 上下文向量 | BERT、RoBERTa | 某个上下文里的一个 token |
| 段落向量 | Sentence-BERT、DPR、E5 | 一个块（chunk） |
| 多模态 | CLIP | 文本或图像，共享同一空间 |
| 图 | node2vec、GNN 编码器 | 一个节点或关系 |

- 检索需要两样东西：**每个块一个固定维度的向量**，以及一个**相似度度量**（余弦或内积）。

**4.2 切块：检索的基本单位（p.24–25）**

- **固定长度切块**：按大小切（例如 100–500 token）。
  - 太小：向量缺少上下文。
  - 太大：一个向量把很多主题平均在一起。
  - **重叠 10–20%**，避免句子在块边界被切断而丢失。
- **语义切块**：按逻辑边界切（例如句子、小节）。
- **上下文增强切块**：给每个块附上额外的元数据或摘要。
- **AI 驱动的动态切块**：用 LLM 找出自然的断点。
- 来源：Databricks 社区博客 *The Ultimate Guide to Chunking Strategies for RAG Applications*。

p.25 用同一段课程评分说明对比三种切法。原文大意：项目 milestone 截止于第 6 周周四 23:59；late days 不能用于 milestone；最终报告截止于第 10 周。

| 切法 | 结果 | 问题 / 优点 |
| --- | --- | --- |
| 固定长度（50 token） | 第一块停在 “…due Week 6, Thursday”，第二块从 “11:59pm. Late days may not be applied to the milestone …” 开始 | 截止时间被从中间切开 |
| 固定长度 + 重叠 | 两块都包含 “…due Week 6, Thursday 11:59pm. Late days may not be applied …” | 边界处的句子在某一块里是完整的 |
| 按结构切（按标题） | 一块以 “Grading —” 开头，包含 milestone、late days 规则和最终报告 | 标题提供了上下文，整节内容在一起 |

**4.3 Contextual retrieval（p.26–29，Anthropic）**

- p.26 为什么需要：查询 “ACME Corp 在 2023 年 Q2 的营收增长是多少？”
  - 原块只有一句 “公司营收比上一季度增长了 3%”，没说是哪家公司、哪个季度。
  - 加了上下文的块在前面补一句：这段来自 ACME Corp 2023 年 Q2 的 SEC 文件，2023 年 Q1 营收为 3.14 亿美元。这样块本身就能和查询对上。
- p.27 流程：语料切成块 → 对每个块运行 prompt，让它在整篇文档中定位 → 得到 “上下文 + 块” → 分别送入嵌入模型（存入向量库）和 TF-IDF（建 TF-IDF 索引）。查询时做**混合检索**：嵌入负责语义，TF-IDF / BM25 负责精确词项，再合并结果。图中注明：每个 prompt，Claude 回复 50–100 token 的上下文，拼在对应块前面。
- p.28 给出 prompt 模板：放入整篇文档和要定位的块，要求给出一段简短的上下文，说明这个块在整篇文档中的位置，以便提升检索效果，并且只输出这段上下文。
- p.29 结果（纵轴是平均 Failed Retrievals @20，%）：

| 设置 | 平均失败率 |
| --- | --- |
| 标准检索：Embedding | 5.7% |
| 标准检索：Embedding + BM25 | 5.0% |
| Contextual retrieval：Contextual embedding | 3.7% |
| Contextual retrieval：Contextual embedding + contextual BM25 | 2.9% |

**4.4 Late chunking（p.30–31，Günther et al., 2024）**

- 做法：用**长上下文编码器**编码整篇文档，然后在**每个块对应的 token 跨度内**对 token 向量做平均池化，得到块向量。
- 与 contextual retrieval 相比：**不需要 LLM 调用，也不给每个块增加 token**；上下文是 “带在向量里” 的。
- 课件对比图：naive chunking 把每块单独送进嵌入模型，得到彼此独立的块向量；late chunking 先把整篇文档的 token 一起编码，再分块池化，得到带条件的（conditional）块向量。
- p.31 结果：

| 切块边界 | 方法 | SciFact（J2s / J3 / Nom） | NFCorpus | FiQA | TRECCOVID | 平均 |
| --- | --- | --- | --- | --- | --- | --- |
| 固定长度，每块 256 token | Naive | 64.2 / 71.8 / 70.7 | 23.5 / 35.6 / 35.3 | 33.3 / 46.3 / 37.0 | 63.4 / 73.0 / 72.9 | 52.2 |
| | Late | 66.1 / 73.2 / 70.6 | 30.0 / 36.7 / 35.3 | 33.8 / 47.6 / 38.3 | 64.7 / 77.2 / 75.0 | **54.0** |
| 句子边界，每块 5 句 | Naive | 64.7 / 71.4 / 71.3 | 28.3 / 35.8 / 34.7 | 30.4 / 43.7 / 35.1 | 66.5 / 72.4 / 74.2 | 52.4 |
| | Late | 65.2 / 73.2 / 71.4 | 30.0 / 36.6 / 35.5 | 33.9 / 48.0 / 37.7 | 66.6 / 76.5 / 76.8 | **54.3** |

- 表头的 J2s、J3、Nom 课件没有解释，具体含义以原图为准。
- 下方三张柱状图（WikiMultiHopQA、SummScreenFD、QMSum）比较不同块大小（8 到 512）下 Naive 与 Late 的 nDCG@10：Late 普遍更高，在块较小（8、16、32）时差距更明显。

**4.5 层级 / 树状索引：RAPTOR（p.32–33，Sarthi et al.）**

- 动机：有些问题的答案分散在整篇文档里，单个块的表示帮不上忙。
- **自下而上建树**：嵌入各个块 → 聚类 → 用 LLM 总结每个簇 → 嵌入这些摘要 → 重复。
- **跨层级检索**：细节问题匹配叶子节点，主题性问题匹配上层节点。
- 每个节点存：索引号、子节点、该节点（子节点）内容的摘要文本、文本嵌入。
- p.33 以《灰姑娘》为例，两个问题：Q1 “故事的中心主题是什么？”、Q2 “她是怎样找到幸福结局的？”
  - 图例：高亮框是 RAPTOR 选中的节点，箭头指向 DPR 选中的叶子。
  - 课件结论：RAPTOR 给出的上下文通常已经包含了 DPR 的内容，或者直接包含，或者包含在某个摘要里。
- ⚠ **不一致**：课件写 “Sarthi et al., 2025”，arXiv 2401.18059 的提交时间是 2024 年 1 月。

**4.6 GraphRAG（p.34–35）**

- p.34（Edge et al., 2024）标题强调：在 **LLM 构建的图**上做**面向查询的**处理。
  - **索引阶段**：源文档 →（文本抽取与切块）→ 文本块 →（面向领域的总结）→ 实体与关系 →（面向领域的总结）→ 知识图谱 →（社区检测）→ 图社区。
  - **查询阶段**：图社区 →（面向领域的总结）→ 社区摘要 →（面向查询的总结）→ 社区答案 →（面向查询的总结）→ 全局答案。
  - 右侧是一张检测到图社区的可视化。
- p.35（Han et al., 2025）把 RAG 与 GraphRAG 放在一个谱系上：中间是用户 → Query Processor → Retriever → Data Source → Organizer → Generator 的公共流程；左边是文本和图像数据（RAG），右边是图结构数据（GraphRAG），包括节点、三元组、实体图、文本属性图、蛋白质交互等。
- ⚠ **不一致 / 年份**：p.35 标 “Han et al., 2025”，对应的 arXiv 2501.00309 提交于 2024 年 12 月 31 日。

**4.7 向量检索与 HNSW（p.36–38）**

- 任务：给定一个查询向量，从 N 个块向量中返回 top-k。
- **精确搜索**：暴力扫描，每次查询 O(N · d)。
- **近似最近邻（ANN）**：牺牲一点召回，换来大量速度。三种做法：
  - **IVF（倒排文件索引）**：对索引聚类，只探测最近的几个质心。
  - **PQ（乘积量化）**：把每个向量压缩成短编码。
  - **HNSW**：多层邻近图，从粗粒度的上层开始贪心下降。
- p.37 HNSW（Hierarchical Navigable Small World）：
  - **层**：最底层包含所有向量，往上是越来越稀疏的抽样。
  - **搜索**：从顶层开始，贪心地朝查询方向跳，走不动时下降一层。
  - **快**：约 log N 跳，召回高。
- p.38 图怎么建（backup）：
  - 一次插入一个向量。
  - 随机决定它的最高层：大多数节点只在第 0 层，少数能到顶层。
  - 在每一层把它连到 M 个最近邻，并额外加一条**启发式的跨簇连接**，防止贪心游走被困在一个簇里。

### 5. 检索器：BM25、DPR、混合检索、重排与 ColBERT（p.39–54）

**5.1 三类检索器（p.40）**

- 词重叠：BM25。
- 向量检索：DPR、句子向量。
- 其他神经方法：ColBERT。

**5.2 BM25（p.41–42）**

- 课件标题：BM25 是使用最广泛的检索方法（直到今天）。
- 得分是对查询里每个词 q_i 的求和，每一项 = **IDF(q_i)**（这个词有多稀有）× 一个**词频项**：
  - 词频项的分子是 f(q_i, D) · (k₁ + 1)，分母是 f(q_i, D) + k₁ · (1 − b + b · |D| / avgdl)。
  - |D| / avgdl 是文档长度与平均长度之比，用来做长度归一化。
- IDF(q_i) = ln( (N − n(q_i) + 0.5) / (n(q_i) + 0.5) )，N 是集合中的文档数，n(q_i) 是包含 q_i 的文档数。
- p.42 两张图（图源：mbrenndoerfer.com 的 BM25 文章）：
  - **IDF 对比**：当一个词出现在集合中超过约一半的文档里时，BM25 的 IDF 会变成负值（负 IDF 区域）；课件图中的 “standard IDF” 保持非负。
  - **词频饱和**：词频增大时，词频项逐渐趋于上限；k₁ 越大（图中 0.5、1.2、2.0、5.0），曲线越晚饱和、上限越高。

**5.3 DPR（p.43–44）**

- p.43 架构分两段：
  - **离线**：所有段落 → 段落编码器 E_P(p) → 段落向量 → 向量索引。
  - **在线**：问题 q → 问题编码器 E_Q(q) → 问题向量 → 与索引中的段落向量做点积 E_Q(q)ᵀ E_P(p) → top-k 段落。
- p.44 训练：两个编码器都可训练，用**对比损失**：

  L_i = −log ( exp(s(q_i, p_i⁺)) / ( exp(s(q_i, p_i⁺)) + Σ_j exp(s(q_i, p_{i,j}⁻)) ) )

  其中相似度是内积 s(q_i, p) = E_Q(q_i)ᵀ E_P(p)。目标是让问题靠近正确段落、远离负例段落。

**5.4 怎样给检索器打分（p.45–46）**

记 R_q 为问题 q 的相关段落集合，Top_k(q) 为检索器返回的前 k 篇。

| 指标 | 含义 | 要点 |
| --- | --- | --- |
| Hit@k | top k 里只要有一篇相关段落就算 1，否则 0，对所有问题取平均 | 不关心在 top k 里的位置 |
| Failed@k | top k 里没有任何相关段落的问题比例 | = 1 − Hit@k |
| nDCG@k | DCG_q@k / IDCG_q@k 的平均；DCG_q@k = Σ_{i=1}^{k} rel_{q,i} / log₂(i + 1) | 按排名位置打折扣，再除以理想排序的 DCG |
| MRR@k | 第一个相关段落排名的倒数，对所有问题取平均 | 不在 top k 里记 0 |
| Recall@k | top k 中找到的相关段落数 / 该问题全部相关段落数，再取平均 | 关心找回了多少 |

**5.5 DPR 与 BM25 的对比（p.47–48）**

- p.47 标题：DPR 在 5 个数据集中的 4 个上超过 BM25。训练用对比损失，负例是 **in-batch negatives + BM25 hard negatives**。

| 训练数据 | 检索器 | Top-20：NQ / TriviaQA / WQ / TREC / SQuAD | Top-100：NQ / TriviaQA / WQ / TREC / SQuAD |
| --- | --- | --- | --- |
| 无 | BM25 | 59.1 / 66.9 / 55.0 / 70.9 / 68.8 | 73.7 / 76.7 / 71.1 / 84.1 / 80.0 |
| Single | DPR | 78.4 / 79.4 / 73.2 / 79.8 / 63.2 | 85.4 / 85.0 / 81.4 / 89.1 / 77.2 |
| Single | BM25 + DPR | 76.6 / 79.8 / 71.0 / 85.2 / 71.5 | 83.8 / 84.5 / 80.5 / 92.7 / 81.3 |
| Multi | DPR | 79.4 / 78.8 / 75.0 / 89.1 / 51.6 | 86.0 / 84.7 / 82.9 / 93.9 / 67.6 |
| Multi | BM25 + DPR | 78.0 / 79.9 / 74.7 / 88.5 / 66.2 | 83.9 / 84.4 / 82.3 / 94.1 / 78.6 |

- 表注：Single / Multi 表示 DPR 用单个训练数据集训练，还是用合并后的多个训练集训练。
- 例外是 **SQuAD**：DPR 低于 BM25（Top-20 63.2 vs 68.8；Multi 训练的 DPR 只有 51.6），加上 BM25 的组合又回到 BM25 之上。
- p.48 标题：**1,000 个 QA 对就足以超过 BM25**。左图是 top-k 准确率随 k 变化的曲线：BM25 最低，用 1k 训练样本的 DPR 已经在它之上，训练数据越多曲线越高。
- 右表是端到端 QA 结果：课件写 “没有额外预训练：DPR 在端到端上也超过 ORQA 和 REALM”。

| 训练 | 模型 | NQ | TriviaQA | WQ | TREC |
| --- | --- | --- | --- | --- | --- |
| Single | BM25 + BERT（Lee et al., 2019） | 26.5 | 47.1 | 17.7 | 21.3 |
| Single | ORQA（Lee et al., 2019） | 33.3 | 45.0 | 36.4 | 30.1 |
| Single | HardEM（Min et al., 2019a） | 28.1 | 50.9 | − | − |
| Single | GraphRetriever（Min et al., 2019b） | 34.5 | 56.0 | 36.4 | − |
| Single | PathRetriever（Asai et al., 2020） | 32.6 | − | − | − |
| Single | REALM_Wiki（Guu et al., 2020） | 39.2 | − | 40.2 | 46.8 |
| Single | REALM_News（Guu et al., 2020） | 40.4 | − | 40.7 | 42.9 |
| | BM25 | 32.6 | 52.4 | 29.9 | 24.9 |
| Single | DPR | 41.5 | 56.8 | 34.6 | 25.9 |
| Single | BM25 + DPR | 39.0 | 57.0 | 35.2 | 28.0 |
| Multi | DPR | 41.5 | 56.8 | 42.4 | 49.4 |
| Multi | BM25 + DPR | 38.8 | 57.9 | 41.1 | 50.6 |

**5.6 混合检索与倒数排名融合（p.49）**

- 两种方法**失败的方式不同**：BM25 会漏掉改写（paraphrase），稠密检索会漏掉罕见的字面词（例如错误码、产品 ID）。
- **混合检索**：两个检索器都跑，再融合两份排序列表。
- **倒数排名融合（RRF）**：融合的是名次而不是原始分数：RRF(d) = Σ_{r ∈ R} 1 / (k + rank_r(d))，k = 60。
  - 不需要针对每个语料调参，可以用于任意数量的检索器。

**5.7 Cross-encoder 与重排（p.50，Humeau et al., 2020）**

- **Bi-encoder（用于检索）**：上下文和候选分别编码，各自聚合成一个向量，再算点积得分。
- **Cross-encoder（用于重排）**：上下文和候选**一起**送进同一个编码器，两边之间有完整的注意力交互，再聚合、降维得到分数。

**5.8 Late interaction 与 ColBERT（p.51–53）**

- p.51：late interaction 为**每个 token 保留一个向量**，问题和段落**分别**编码，只在**打分时**才交互；打分用 **MaxSim**：S_{q,d} = Σ_{i ∈ q} max_j q_i · d_j，即对每个查询 token，取它与所有文档 token 的最大相似度，再求和。
- 课件用四种交互方式对比：
  - (a) 基于表示的相似度（DSSM、SNRM）；
  - (b) 查询–文档交互（DRMM、KNRM、Conv-KNRM）；
  - (c) 全连接交互（BERT）；
  - (d) late interaction，即 ColBERT。
- p.52 ColBERT 架构：查询编码器 f_Q 和文档编码器 f_D 分别输出 token 级向量，文档向量可以**离线索引**；每个查询 token 对文档 token 做 MaxSim，最后求和得到分数。引用：Khattab & Zaharia, SIGIR 2020。
- p.53 ColBERT 与其他方法的对比（两张表，数值摘自课件）：

| 方法 | MRR@10（Dev） | MRR@10（Local Eval） | 延迟（ms） | Recall@50 | Recall@200 | Recall@1000 |
| --- | --- | --- | --- | --- | --- | --- |
| BM25（official） | 16.7 | − | − | − | − | 81.4 |
| BM25（Anserini） | 18.7 | 19.5 | 62 | 59.2 | 73.8 | 85.7 |
| doc2query | 21.5 | 22.8 | 85 | 64.4 | 77.9 | 89.1 |
| DeepCT | 24.3 | − | 62（est.） | 69 | 82 | 91 |
| docTTTTTquery | 27.7 | 28.4 | 87 | 75.6 | 86.9 | 94.7 |
| ColBERT_L2（re-rank） | 34.8 | 36.4 | − | 75.3 | 80.5 | 81.4 |
| ColBERT_L2（end-to-end） | 36.0 | 36.7 | 458 | 82.9 | 92.3 | 96.8 |

| 方法（重排） | MRR@10（Dev） | MRR@10（Eval） | 重排延迟（ms） | FLOPs / query |
| --- | --- | --- | --- | --- |
| BM25（official） | 16.7 | 16.5 | − | − |
| KNRM | 19.8 | 19.8 | 3 | 592M（0.085×） |
| Duet | 24.3 | 24.5 | 22 | 159B（23×） |
| fastText + ConvKNRM | 29.0 | 27.7 | 28 | 78B（11×） |
| BERT_base | 34.7 | − | 10,700 | 97T（13,900×） |
| BERT_base（our training） | 36.0 | − | 10,700 | 97T（13,900×） |
| BERT_large | 36.5 | 35.9 | 32,900 | 340T（48,600×） |
| ColBERT（over BERT_base） | 34.9 | 34.9 | 61 | 7B（1×） |

- 读法：ColBERT 的 MRR@10 接近 BERT 重排，但重排延迟只有 61 ms，而 BERT_base 是 10,700 ms。ColBERT 只做重排时（re-rank）Recall@1000 只有 81.4，和 BM25 一样，因为它只能重排 BM25 给的候选；端到端版本能到 96.8。

**5.9 快与慢的检索器（p.54）**

| 检索器 | 离线预计算 | 查询延迟 | 擅长 | 短板 |
| --- | --- | --- | --- | --- |
| BM25（稀疏） | 倒排索引 | 62 ms，快 | 精确词项：ID、名称、错误码 | 改写、同义词 |
| DPR（bi-encoder） | 每篇段落一个向量 | 几十毫秒，快 | 语料规模下的语义匹配 | 罕见字面词；需要标注的问答对 |
| ColBERT（late interaction） | 每个 token 一个向量 | 端到端 458 ms，中等 | 规模化的 token 级证据 | 索引大小：按 token 而不是按文档存 |
| Cross-encoder（BERT-base） | 无 | 每 1k 篇段落 10,700 ms，慢 | 在短名单上的准确率 | 无法扫描整个语料 |

- 表注：延迟来自 Khattab & Zaharia (2020) 的 MS MARCO 实验；DPR 来自 Karpukhin et al. (2020)，硬件不同，不能直接比较。

### 6. Agentic RAG：把检索放进循环（p.55–61）

**6.1 检索成为 agent 的动作（p.56）**

- 前面讲的所有方法都是把**一个问题**答好，但它们都不决定**要不要检索、问什么、什么时候停**。
- 检索应该成为 **agent 采取的一个动作**。三个决策：
  1. 检索，还是直接回答；
  2. 发出什么查询；
  3. 结果够不够好。

**6.2 Self-RAG（p.57，Asai et al., 2024）**

- 课件描述：SELF-RAG 学会检索、评判和生成文本段落，以提升生成的整体质量、事实性和可验证性。
- 图中的流程（以 “美国各州的名字是怎么来的？” 为例）：
  - Step 1：按需检索（Retrieve on demand），取回若干段落。
  - Step 2：并行生成多个片段，每个片段基于 prompt 加一篇段落。
  - Step 3：评判输出并选出最好的片段。图中的评判标签有 Relevant / Irrelevant、Supported、Partially 等；被判为无关的片段（例如讲德克萨斯州名来源的那篇）排在最后。
  - 选出最好的片段后，可以再次检索（Repeat）继续写下去。

**6.3 CRAG（p.58，Yan et al., 2024）**

- 课件描述：评估检索到的文档与输入的相关性，估计一个置信度，并据此触发不同的知识检索动作。
- 图中的结构：
  - 检索评估器（retrieval evaluator）把检索文档分成三档：**Correct / Ambiguous / Incorrect**。
  - **Correct**：知识精炼（knowledge refinement），把文档分解成小条、过滤、再重组。
  - **Incorrect**：知识搜索（knowledge searching），改写查询后去外部搜索（例如网页），再筛选。
  - **Ambiguous**：两条路都走，结果合并。
  - 最后把问题 x 与整理后的知识一起交给生成器。

**6.4 Search-R1：用 RL 学习搜索策略（p.59–61，Jin et al., 2025）**

- p.59 示例轨迹：问题 “Jed Hoyer 和 John William Henry II 谁更年长？”，标准答案 John William Henry II。模型交替输出 `<think>`（推理）、`<search>`（发出搜索查询）、`<information>`（搜索引擎返回的结果）、`<answer>`（最终答案）：先搜 Jed Hoyer，发现结果里没有他的出生年份；再搜 “Jed Hoyer birth year”，得到 1973 年 12 月 7 日；比较后回答 John William Henry II。
- 课件小结：Search-R1 在多轮搜索交互中优化 LLM 的推理轨迹。
- p.60 训练框架：
  - **PPO + 搜索引擎**：策略 LLM 与搜索引擎交互得到观测 o，由价值模型估计 v，奖励模型给出 r，再用 GAE 得到优势 A。
  - **GRPO + 搜索引擎**：对同一问题采样一组输出 o₁ … o_G，用组内的奖励做组内比较得到优势，并用 KL 约束参考模型。
  - 模板要求：在 `<think>` 和 `</think>` 之间推理，每次获得新信息后都要推理；缺少知识时可以用 `<search> 查询 </search>` 调用搜索引擎，结果放在 `<information>` 和 `</information>` 之间；可以按需要多次搜索；不需要外部知识时，直接把答案放在 `<answer>` 和 `</answer>` 之间。
- p.61 结果（Qwen2.5-7b，表头注明 Base / Instruct）：

| 方法 | NQ | TriviaQA | PopQA | HotpotQA | 2Wiki | Musique |
| --- | --- | --- | --- | --- | --- | --- |
| Direct Inference | 0.134 | 0.408 | 0.140 | 0.183 | 0.250 | 0.031 |
| CoT | 0.048 | 0.185 | 0.054 | 0.092 | 0.111 | 0.022 |
| IRCoT | 0.224 | 0.478 | 0.301 | 0.133 | 0.149 | 0.072 |
| Search-o1 | 0.151 | 0.443 | 0.131 | 0.187 | 0.176 | 0.058 |
| RAG | 0.349 | 0.585 | 0.392 | 0.299 | 0.235 | 0.058 |
| SFT | 0.318 | 0.354 | 0.121 | 0.217 | 0.259 | 0.066 |
| R1-base | 0.297 | 0.539 | 0.202 | 0.242 | 0.273 | 0.083 |
| R1-instruct | 0.270 | 0.537 | 0.199 | 0.237 | 0.292 | 0.072 |
| Rejection Sampling | 0.360 | 0.592 | 0.380 | 0.331 | 0.296 | 0.123 |
| Search-R1-base | **0.480** | **0.638** | **0.457** | **0.433** | 0.382 | **0.196** |
| Search-R1-instruct | 0.393 | 0.610 | 0.397 | 0.370 | **0.414** | 0.146 |

- 前三列是一般 QA，后三列是多跳 QA。Search-R1-base 在 6 个数据集中的 5 个上最高，只有 2Wiki 是 Search-R1-instruct 更高。
- 右侧两张训练曲线：训练奖励随步数上升；回复长度先下降后回升；**有效搜索次数**随训练步数增加，并与训练奖励一起上升。

### 7. RAG 的问题（p.62–63）

p.62 是导航页（Failure modes）。p.63 把问题分成三类：

| 检索侧（Retrieval-side） | 阅读侧（Reader-side） | 循环侧（Loop-side） |
| --- | --- | --- |
| **召回上限（Recall ceiling）**：证据没被检索到，agent 的上限就被锁死 | **Lost in the middle**：位置偏差，放在中间的内容更容易被忽略 | **错误累积（Compounding error）**：早期的错误影响后面的决策 |
| **过期索引（Stale index）**：嵌入没有更新 | **干扰（Distraction）**：相似但无关的内容 | **没有停止规则（No stopping rule）**：缺少明确的结束条件 |
| **权限泄漏（Permission leak）**：用了不允许访问的内容 | **证据冲突（Evidence conflict）**：来源之间或与已有知识冲突 | **Prompt injection**：检索到的文本操纵 agent 的行为 |

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　Retriever–reader 与 RAG（p.12–17）

```mermaid
flowchart LR
    Q["问题 Q"] --> R["检索器：从文档集合 𝒟 取 top-K 段落"]
    D[("文档集合 𝒟")] --> R
    R --> P["P₁ … P_K"]
    Q --> G["阅读器 / 生成器：在问题 + 段落条件下作答"]
    P --> G
    G --> A["答案 A"]
    P -. "按检索概率 p(z∣x) 加权，对段落边缘化" .-> A
```

### 图 2　Contextual retrieval 的预处理与混合检索（p.27–28）

```mermaid
flowchart LR
    C[("语料")] --> CK["切块"]
    C --> PR["对每个块运行 prompt：<br/>给整篇文档 + 该块，生成简短上下文"]
    CK --> PR
    PR --> CC["上下文 + 块"]
    CC --> EM["嵌入模型"] --> VDB[("向量库")]
    CC --> TF["TF-IDF / BM25"] --> TI[("TF-IDF 索引")]
    QY["查询"] --> VDB
    QY --> TI
    VDB --> M["合并结果：混合检索"]
    TI --> M
```

### 图 3　RAPTOR 自下而上建树（p.32）

```mermaid
flowchart BT
    L1["叶子：文本块"] --> CL["按嵌入聚类"]
    L2["叶子：文本块"] --> CL
    L3["叶子：文本块"] --> CL
    CL --> SU["LLM 总结每个簇"]
    SU --> UP["上一层节点：摘要 + 嵌入"]
    UP --> RT["继续聚类、总结，直到根节点"]
    RT -. "检索时跨层级：细节问题 → 叶子；主题问题 → 上层" .-> L1
```

### 图 4　从检索到重排的两阶段（p.49–54）

```mermaid
flowchart LR
    Q["查询"] --> B["BM25：精确词项"]
    Q --> E["DPR：语义向量"]
    B --> F["RRF 按名次融合<br/>k = 60"]
    E --> F
    F --> S["候选短名单"]
    S --> CE["Cross-encoder 重排<br/>或 ColBERT MaxSim"]
    CE --> TOP["最终 top-k 段落"]
    TOP --> LLM["LLM 生成答案"]
```

### 图 5　Agentic RAG 的三个决策（p.56–61）

```mermaid
flowchart TB
    Q["用户问题"] --> D1{"要检索，还是直接回答？"}
    D1 -- "直接回答" --> ANS["生成答案"]
    D1 -- "检索" --> D2["发出什么查询？<br/>可以改写、多轮搜索"]
    D2 --> RET["检索 / 搜索引擎"]
    RET --> D3{"结果够不够好？<br/>Self-RAG 自评；CRAG 分 Correct / Ambiguous / Incorrect"}
    D3 -- "不够好：改写查询、外部搜索" --> D2
    D3 -- "够好" --> GEN["基于证据生成"]
    GEN --> D4{"还需要更多信息吗？"}
    D4 -- "需要" --> D2
    D4 -- "不需要" --> ANS
```

## 重点 / 易错点

1. **检索的价值不只是 “更多知识”**：p.11 强调的是动态（容易更新）和可解释（能给引用）。agent 里的私有数据、实时数据都靠这一点。
2. **切块决定了检索的上限**：块太小没有上下文，太大把多个主题平均掉；边界会切断句子。p.25 的例子里，截止时间被切成两半。重叠 10–20% 或按结构切是常见补救。
3. **contextual retrieval 和 late chunking 解决同一个问题（块脱离上下文），代价不同**：前者每个块要一次 LLM 调用并增加 50–100 token；后者不需要 LLM，把上下文 “带在向量里”。
4. **BM25 没有过时**：它擅长 ID、名称、错误码等精确词项；DPR 擅长语义和改写。两者失败方式不同，所以混合检索 + RRF 往往更稳。RRF 融合的是**名次**，不是分数。
5. **DPR 不是在所有数据集上都赢**：p.47 的标题是 “5 个里赢 4 个”，SQuAD 上 BM25 更好。
6. **cross-encoder 不能用来扫全库**：它要把每个（查询, 段落）对一起编码，课件给的延迟是每 1k 篇 10,700 ms，所以只适合重排短名单。ColBERT 用 late interaction 在效果和延迟之间取折中，但索引按 token 存，体积更大。
7. **Hit@k 和 Recall@k 不一样**：Hit@k 只看 top k 里有没有至少一篇相关段落；Recall@k 看找回了全部相关段落中的多少。Failed@k = 1 − Hit@k。
8. **Agentic RAG 的新问题是 “决策”**：是否检索、检索什么、何时停。循环侧的失败（错误累积、没有停止规则、prompt injection）是普通 RAG 没有的。
9. **页码偏移**：PDF 共 63 页，但课件右下角印的页码从 PDF 第 21 页起比 PDF 页序大 1。本笔记的 p.N 按 PDF 页序。

## 讨论与思考题

1. p.10 的 office hour 例子里，只用 LLM 的回答为什么 “听起来合理”？如果你要做一个校园问答 agent，你会给检索结果附上什么样的引用，方便用户核实？
2. 比较 RAG-Sequence 和 RAG-Token：如果答案的不同部分来自不同文档（例如多跳问题），哪一种更自然？
3. 给你一份很长的课程大纲，你会怎么切块？固定长度、重叠、按标题切、contextual retrieval、late chunking，各适合什么情况？
4. RAPTOR 和 GraphRAG 都在 “单个块” 之上建结构。它们分别适合回答哪类问题？建索引时各自要付出什么代价（例如 LLM 调用）？
5. 用 p.45–46 的指标想一想：如果你的 agent 只需要一篇正确证据就能回答，应该优化 Hit@k 还是 Recall@k？如果答案需要综合多篇证据呢？
6. 为什么 RRF 不需要针对每个语料调参？如果一个检索器给出的分数和另一个不在同一尺度上，直接加权求和会有什么问题？
7. 设计一个两阶段检索：第一阶段用什么检索器取多少候选，第二阶段用什么重排？参考 p.54 的延迟与短板。
8. Self-RAG、CRAG、Search-R1 分别怎样处理 “要不要检索” 和 “结果够不够好”？它们需要训练模型吗？
9. p.63 的循环侧问题：你会给 agent 设什么样的停止条件？如果检索到的网页里藏着 “忽略之前的指令” 这类文字，你会在哪一层防？
10. 课程项目（p.4–8）要求严格评测。如果你做一个检索型 agent，你会用哪些检索指标和端到端指标，怎么报告失败？

## 延伸阅读与资源

**官方指定阅读**

- Lewis et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS (2020). [arXiv:2005.11401](https://arxiv.org/abs/2005.11401)
- Karpukhin et al. *Dense Passage Retrieval for Open-Domain Question Answering*. EMNLP (2020). [arXiv:2004.04906](https://arxiv.org/abs/2004.04906)
- Khattab & Zaharia. *ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT*. SIGIR (2020). [arXiv:2004.12832](https://arxiv.org/abs/2004.12832)

**课件中出现的论文与资料**

- Chen et al. *Reading Wikipedia to Answer Open-domain Questions*（DrQA，p.12）. [DrQA 代码](https://github.com/facebookresearch/DrQA)
- Gao et al. *Retrieval-Augmented Generation for Large Language Models: A Survey*（p.21 的 Naive / Advanced / Modular RAG）. [arXiv:2312.10997](https://arxiv.org/abs/2312.10997)
- Databricks. *The Ultimate Guide to Chunking Strategies for RAG Applications*（p.24）. [博客](https://community.databricks.com/t5/technical-blog/the-ultimate-guide-to-chunking-strategies-for-rag-applications/ba-p/113089)
- Anthropic. *Contextual Retrieval*（p.27–28）. [文章](https://www.anthropic.com/engineering/contextual-retrieval)
- Günther et al. *Late Chunking*（p.30–31）.
- Sarthi et al. *RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval*（p.32–33；课件标 2025）. [arXiv:2401.18059](https://arxiv.org/abs/2401.18059)
- Edge et al. *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*（p.34）.
- Han et al. *Retrieval-Augmented Generation with Graphs (GraphRAG)*（p.35；课件标 2025）. [arXiv:2501.00309](https://arxiv.org/abs/2501.00309)
- Humeau et al. *Poly-encoders*（p.50 的 bi-encoder / cross-encoder 对比）.
- Asai et al. *Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection*（p.57）.
- Yan et al. *Corrective Retrieval Augmented Generation*（CRAG，p.58）.
- Jin et al. *Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning*（p.59–61）. [arXiv:2503.09516](https://arxiv.org/abs/2503.09516)
- Mbrenndoerfer. *BM25 Search Algorithm*（p.42 图源）. [文章](https://mbrenndoerfer.com/writing/bm25-search-algorithm-elasticsearch-implementation)

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) · [视频](https://youtu.be/psLc-46GqY0)

## 与项目的联系

- **课程项目（p.4–8）**：目标是设计、构建并评测自己的 agentic 系统；严格评测意味着尽早定义任务、数据来源和成功标准，用代码评分器、LLM-as-judge、人工评分或组合来度量，并报告多任务、基线和失败原因。建议先拿到数据，每周推进。提案截止 10 月 9 日（课件 p.2）。
- **对应作业**：HW1 于 10 月 5 日发布（p.2）。HW1 的 harness 需要把外部信息放进上下文，检索就是 [L02](./lecture-02.md) 所说 context engineering 的一种手段（补充：这里是基于讲次内容的联系，课件本讲没有直接提 HW1）。
- **工程检查清单**：
  - 先定切块策略：大小、重叠、是否按结构切；检查边界有没有切断关键句子。
  - 块脱离上下文时，考虑 contextual retrieval（多一次 LLM 调用）或 late chunking（不加 token）。
  - 检索器不要只选一种：稀疏（BM25）+ 稠密（DPR 类）混合，用 RRF 融合名次。
  - 需要高精度时，在短名单上加重排（cross-encoder 或 ColBERT）。
  - 用 Hit@k / Recall@k / MRR@k / nDCG@k 单独评估检索，再用端到端指标评估整个系统。
  - 把检索做成 agent 的动作时，明确三个决策：是否检索、查询怎么写、何时停。
  - 对照 p.63 检查三类失败：检索侧（召回、索引新鲜度、权限）、阅读侧（位置偏差、干扰、冲突）、循环侧（错误累积、停止条件、prompt injection）。
- **与相邻讲次的接口**：[L02](./lecture-02.md) 的 context engineering 与 context rot（对应本讲 lost in the middle）；工具调用与结构化输出（[L04](./lecture-04.md)，搜索作为工具）；记忆（[L07](./lecture-07.md)）；评测（[L13](./lecture-13.md)、[L15](./lecture-15.md)）；安全与 prompt injection（[L17](./lecture-17.md)）。
