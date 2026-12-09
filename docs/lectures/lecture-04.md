---
title: "L04 Tool Use & Function Calling"
lecture: 4
date: "2026-10-05"
status: complete
theme: "Building Blocks"
speakers: "Diyi Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture04.pdf"
video: "https://youtu.be/s0S38lz6O7M"
tags:
  - tools
  - function-calling
  - mcp
  - toolformer
  - gorilla
  - evaluation
---

# L04 Tool Use & Function Calling

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 68 页。p.1–13 右下角印的页码与 PDF 页序一致；从 p.14 起印的页码比 PDF 页序大 1，从 p.65 起大 3（最后一页印的是 71），部分页面没有印页码。文中的 “p.N” 一律指 PDF 页序，即在 PDF 阅读器里跳转用的页码。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：LLM 算不准、不知道训练后的事、也够不着外部系统，所以要给它工具；这一讲沿着 “让模型适应工具” 到 “让工具描述适应任何模型” 这条线，讲了 Toolformer、ToolkenGPT、ToolLLM、Gorilla 这几种学习调用工具的方法，再讲 REST → function calling → MCP 三代标准接口，最后用 BFCL、ToolBench、τ-bench 讲怎么评测工具使用，并按单次调用、多步链、对话三个层面列出常见失败。开场先用几页收尾 L03 的 RAG。

**学习目标（p.3）**：理解 LLM 为什么需要工具、模型怎样学会调用工具、工具怎样通过标准接口暴露出来，以及怎样评测工具使用。

**本讲结构（p.3，课件在 p.14、p.21、p.36、p.46、p.57 重复这张目录）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 通知与 RAG 收尾 | 通知；RAG 的三类问题；上下文用不满、检索文档数饱和、引用幻觉、大海捞针 | p.1–13 |
| Why tools? | LLM 的乘法与推理短板；三类 “做不到”及对应工具 | p.14–17 |
| What are tools? | 工具的定义、使用场景分类、计算器示例 | p.18–20 |
| Learning to call tools | Toolformer 的三步数据构造与结果；ToolkenGPT | p.21–35 |
| Scaling to many tools | ToolLLM；幻觉问题；Gorilla 的数据、RAT、AST 匹配；四种方法对比 | p.36–45 |
| Standard interfaces | 为什么要标准接口；REST、function calling、MCP；FastMCP 示例与鉴权 | p.46–56 |
| Evaluating tool use | BFCL、ToolBench、τ-bench 与 pass^k；失败模式；总结 | p.57–68 |

**读完你应该能回答**：

1. 为什么 “检索很多文档塞给模型” 行不通？p.6–7 的两组结果分别说明了什么？
2. LLM 在哪三类事情上需要工具？各举一个对应的工具。
3. Toolformer 怎样在没有人工标注的情况下构造带 API 调用的训练数据？过滤的判据是什么？
4. ToolkenGPT 把工具当成什么？它的训练只更新哪部分参数？
5. Gorilla 的 retrieval-aware training 解决什么问题？AST 子树匹配怎样度量幻觉？
6. REST、function calling、MCP 三代接口分别面向谁？各自的局限是什么？
7. MCP 里 host、client、server 分别是什么？`tools/list` 与 `tools/call` 各返回什么？
8. pass^k 与 pass@k 有什么区别？为什么 τ-bench 用 pass^k？
9. 工具使用的失败可以分哪三层？各举两个例子。

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| Lost in the middle | 相关文档放在长上下文中间时，模型利用它的准确率明显下降 | p.6 |
| 引用幻觉 | RAG 的引用本身也是 LLM 生成的，可能不支撑或不存在 | p.8–10 |
| Needle in a haystack | 在不同上下文长度、不同深度埋一句事实，测模型能否取回 | p.11–12 |
| 工具（tool） | 在 LM 外部运行的程序的函数接口，LM 生成函数调用和参数来使用它 | p.18 |
| Toolformer | LM 自监督地给文本插入 API 调用，只保留能降低后续 token 损失的调用，再微调 | p.22–31 |
| Toolken（ToolkenGPT） | 每个工具表示成一个新 token 并学一个嵌入，触发后切换到工具模式补参数 | p.32–35 |
| ToolLLM / ToolBench | 从 RapidAPI 收集 16k+ 真实 API，用 ChatGPT 生成指令与解题路径，微调出 ToolLLaMA，并配 API 检索器 | p.37–38、p.61–62 |
| Gorilla | 在 1,645 个 ML API 上用 GPT-4 self-instruct 生成数据微调 LLaMA，可接检索器 | p.40–44 |
| RAT（Retrieval-Aware Training） | 微调时混入正确和错误的检索结果，让模型学会用或忽略检索上下文 | p.42 |
| AST 子树匹配 | 把生成的 API 调用解析成 AST，检查它是否是 API 库中某个调用树的子树，以此判断幻觉 | p.43 |
| REST API | 面向人的 HTTP 接口：端点 + 文档，每个服务单独鉴权，没有机器可读的契约 | p.48–49 |
| Function calling | 每个工具一份 JSON Schema，模型输出工具名 + 参数，harness 校验并分发 | p.48、p.50 |
| MCP | 一个协议对接任何客户端；server 暴露 tools / resources / prompts，运行时发现 | p.48、p.51–56 |
| MCP host / client / server | AI 应用（host）为每个 server 建一个 client，一对一专用连接；server 可在本地或远程 | p.52 |
| `tools/list` / `tools/call` | MCP 的工具发现与执行请求（JSON-RPC 2.0） | p.53–54 |
| BFCL | 伯克利函数调用排行榜：AST 离线评测、执行评测、多轮状态评测，含相关性检测 | p.58–60 |
| τ-bench | 工具–agent–用户三方交互的评测：模拟用户 + 领域政策 + 数据库终态评分 | p.63–66 |
| pass^k | k 次独立尝试**全部**成功的概率，奖励可靠性与一致性；对比 pass@k 是 “至少一次成功” | p.64 |

## 详细笔记

### 1. 通知与 RAG 收尾（p.1–13）

**1.1 封面与通知（p.1–2）**

- p.1 封面标题是 “Tool Use”，主讲 Diyi Yang。
- p.2 通知：项目提案示例见 Canvas；算力额度（感谢 Google、Tinker、Laude，之后还会有更多）；**作业 1 今天发布**；**提案 10 月 9 日（周五）截止**。

**1.2 RAG 的三类问题（p.4，p.13 重复）**

这张表与 L03 最后一页相同：

| 检索侧 | 阅读侧 | 循环侧 |
| --- | --- | --- |
| 召回上限：缺失的证据限制了 agent | Lost in the middle：位置偏差 | 错误累积：早期错误影响后续决策 |
| 索引过期：嵌入没有更新 | 干扰：相似但无关的内容 | 没有停止规则：缺少明确的结束条件 |
| 权限泄漏：用到了无权访问的内容 | 证据冲突：来源或知识之间矛盾 | Prompt injection：检索到的文本操纵 agent |

**1.3 能用多少文档？（p.5–7）**

- p.5 抛出问题：为什么不多检索一些文档，全部塞给 LM？
- p.6 引用 Liu et al. 2023（*Lost in the Middle*）：在 10、20、30 篇检索文档（约 2K、4K、6K token）三种设置下，把含答案的文档放在不同位置，准确率呈 U 形，放在中间时最低。对照：GPT-3.5-Turbo 闭卷（不给文档）最好约 56%，oracle（只给相关文档）约 88.5%。也就是说，文档放在中间时，效果可能还不如闭卷。
- p.7 实际情况：检索器的召回（课件图中黄色那条，Contriever recall）随文档数增加缓慢升到约 90%，但各模型的 RAG 表现在 **10–20 篇之后就饱和了**。多塞文档并不能把召回的提升转成答案的提升。

**1.4 引用与幻觉（p.8–10）**

- p.8：RAG 独有的好处是能给出来源引用，但这些引用本身也是 LLM 生成的，所以也可能是幻觉。问题是：这种情况有多频繁？
- p.9 引用 Liu et al. 2023 对生成式搜索引擎（Bing Chat、NeevaAI、perplexity.ai、YouChat）的评测：
  - 评分者觉得输出**好读、有用**：感知有用性平均 4.50、流畅度平均 4.48（满分 5）。
  - 但**引用精确率**平均只有 74.5%，**引用召回率**平均只有 51.5%（YouChat 召回仅 11.1%）。
- p.10 两张截图作为现实例子：一是 GPTZero 的调查（2026 年 1 月），分析了 4,841 篇 2025 年的录用论文，发现至少 100 篇有确认的幻觉引用；二是 ICLR 的公告 *Taking Actions on Hallucinated References*：用工具自动抽取投稿的参考文献并与文献库、网页搜索比对，再经领域主席和程序主席人工复核，确认含幻觉引用的投稿被直接拒稿（desk reject），同时开放申诉渠道。截图标题被遮挡的部分以原文为准。

**1.5 大海捞针（p.11–12）**

- p.11–12 是 needle-in-a-haystack 压力测试的热力图（gkamradt 的开源项目）：在文档的不同深度埋一句事实，在不同上下文长度下让模型取回。
  - Claude 2.1（200K）：随上下文变长，取回准确率逐步下降，失败点分布很广。
  - GPT-4（1106-preview，128K）：在 15 种深度 × 15 种长度（1K 到 128K）上测试；短上下文几乎全对，失败集中在约 73K token 以上的长上下文，且事实放在文档 10%–50% 深度附近时最明显（课件图上的标注）。
- 结论与 p.6 一致：上下文窗口 “装得下” 不等于模型 “用得上”。

### 2. 为什么需要工具（p.14–17）

- p.15：LLM 连一些看似简单的问题都会出错。课件引用一张 o1-mini 的多位数乘法准确率热力图（来自 Yuntian Deng 的 X 帖子）：位数增大后准确率迅速下降；另一处截图写着 GPT-4 在乘法上只有 59% 准确率。
- p.16 Dziri et al. 2023（*Faith and Fate*）：GPT-4 零样本在多位数乘法、逻辑谜题（房子与属性数）、动态规划三类任务上，问题规模一变大准确率就掉到接近 0。例如乘法中 1×1 位为 1.0，5×5 位只有 0.0x；GPT-3 / GPT-3.5 在 DP 上更差。
- p.17 **为什么要工具**：三类 “做不到”，各配一类工具：

| LLM 做不到的事 | 具体是 | 对应工具 |
| --- | --- | --- |
| 算不了 | 大规模算术 | 计算器、代码解释器 |
| | 多步逻辑演绎 | 符号求解器、验证器 |
| | 精确、可验证的操作 | 确定性执行 |
| 训练时没见过 | 长尾事实 | 网页搜索、检索 |
| | 训练截止之后的事件 | 实时 API、新闻源 |
| | 私有、专有数据 | 基于内部语料的 RAG |
| 够不着 | 非语言接口（API、数据库） | Function calling、MCP |
| | 物理世界 | 浏览器、机器人 |
| | 实时状态（时间、价格、传感器） | 时钟、传感器、行情数据 |

### 3. 什么是工具（p.18–20）

- p.18 定义（Wang et al. 2024，*What Are Tools Anyway?*）：**LM 使用的工具，是对一个在 LM 外部运行的计算机程序的函数接口；LM 生成函数调用和输入参数来使用它。** 示意图里工具的作用分三种：扩展（extend，比如 `get_time()` 获取真实世界信息）、辅助（facilitate，比如计算器做精确计算），以及只靠文本生成的基础方式作对比。
- p.19 使用场景分类（同一篇综述）：

| 类别 | 示例工具签名 |
| --- | --- |
| 知识获取 | `sql_executor(query)`、`search_engine(query)`、`retriever(query)` |
| 计算 | `calculator(formula)`、`python_interpreter(program)`、`worksheet.insert_row(row, index)` |
| 与世界交互 | `get_weather(city_name)`、`get_location(ip)`、`calendar.fetch_events(date)`、`email.verify(address)` |
| 非文本模态 | `cat_image.delete(image_id)`、`spotify.play_music(name)`、`visual_qa(query, image)` |
| 专门技能的 LM | `QA(question)`、`translation(text, language)` |

- p.20 最基本的例子：问 “17,423 × 892 是多少？” → 模型生成 `calculate(17423 × 892)` → 计算器返回结果 → 模型回答 15,541,316。

### 4. 学习调用工具：Toolformer 与 ToolkenGPT（p.21–35）

**4.1 Toolformer 是什么（p.22–24）**

- p.22 Schick et al. 2023：训练 LM 自己决定**调用哪个 API、什么时候调用、传什么参数、怎样利用结果**。方法是自监督学习，每个 API 只需少量示范。
- p.23 候选工具五个：问答系统、计算器、（Wikipedia）搜索引擎、翻译系统、日历。例子：“匹兹堡还有什么别名？”→ The Steel City；`3435*235/9` → 89691.67；日历 → “2019 年 3 月 10 日，周四”等。
- p.24 方法总述：先构造一个**带 API 调用的增强数据集**，再用它微调 GPT-J（6B）。

**4.2 三步构造数据（p.25–29）**

1. **采样 API 调用（p.25）**：对输入文本 x，找出模型认为 “这里该插 API 调用” 的概率 pᵢ 超过阈值 τₛ 的位置 i，在每个位置采样 m 个候选调用 cᵢ¹…cᵢᵐ。用的是少样本 prompt，例如让模型给 “Pittsburgh is known as the Steel City.” 加上 `[QA("What other name is Pittsburgh known by?")]`。
2. **执行 API 调用（p.26）**：真的去执行这些调用，拿到结果，写回文本：`[QA("…") → the Steel City]`。
3. **过滤 API 调用（p.27–28）**：用加权交叉熵损失 L 衡量后续 token 的预测难度，比较三种情况：
   - L_A：不调用 API；
   - L_B：调用 API 但不给结果；
   - L_C：调用 API 并给出结果。
   - 有用度 = min(L_A, L_B) − L_C，只保留超过阈值 τ_f 的调用。
   - p.28 的数值例子：L_A = 2.5，L_B = 2.1，L_C = 0.8，有用度 = min(2.5, 2.1) − 0.8 = 1.3；同一个位置若 QA 返回 “United States”，则会因为降不了损失而被过滤。

- p.29 有用度分数举例：日历结果 “今天是 2017 年 3 月 9 日周四” 帮助预测后面的日期，得分 2.11；计算器 `735 / 499 → 1.47` 得分 1.59；一个答非所问的 QA 调用得分 −1.23，会被丢掉。

**4.3 结果（p.30–31）**

- p.30 柱状图（GPT-J 6B / Toolformer 6B / GPT-3 175B）：

| 任务 | GPT-J | Toolformer | GPT-3 |
| --- | --- | --- | --- |
| 事实补全 | 18.3 | 33.3 | 24.7 |
| 问答 | 25.3 | 31.0 | 39.3 |
| 数学 | 7.7 | 37.7 | 14.7 |
| 时间 | 4.0 | 27.0 | 1.0 |
| 多语言 | 11.0 | 11.0 | 4.0 |

  6B 的 Toolformer 在事实补全、数学、时间上超过 175B 的 GPT-3；问答上仍不如 GPT-3；多语言上与 GPT-J 持平。（补充：原论文按 LAMA、数学、QA、多语言、时间等各个子数据集分别报告分数，课件图是按任务类别汇总后的数，细分数字以论文为准。）

- p.31 在不同规模的 GPT-2 上对比 “启用 / 禁用 Toolformer”：在 LAMA、数学、QA 三类基准上，**模型越大，用工具带来的提升越明显**；很小的模型几乎用不好工具。

**4.4 ToolkenGPT：把工具当成 “词”（p.32–35）**

- p.32 Hao et al.：每个工具表示成一个 token（“toolken”）并学一个嵌入；toolken 一旦被预测出来，LM 就去补全这个工具的参数并执行。
- p.33 框架：下一个 token 的分布是 softmax([W_ν; W_τ] · h)，即把词表嵌入 W_ν 和 toolken 嵌入 W_τ 拼在一起。流程分五步：
  1. 预测到 toolken：切换模式；
  2. 暂停生成：上下文移到一个新 prompt；
  3. 工具模式 prompt：包含 `[tool](args)` 语法的示范；
  4. 填参数：交给上下文学习做；
  5. 工具执行：返回值回到推理模式继续生成。
- p.34 学习 toolken 嵌入：训练句 “the area is 256 square feet” 改写成 “the area is [square] [N/A] [N/A] square feet”：toolken 放在第一个结果 token 的位置，其余结果 token 记为 N/A、不计损失。损失只在 toolken 位置计算，**LM 本身冻结，只训练 W_τ**。训练数据可以是带真值工具调用的数据集，也可以是合成数据。
- p.35 结果：GSM8K-XL 上 ToolkenGPT 0.33（ReAct 0.32、CoT 0.18、0-shot ChatGPT 0.17）；FuncQA 单跳 0.73、多跳 0.15（其他方法多跳只有 0.03–0.09）。工具数量从 30 增加到 234 时，有监督训练的 ToolkenGPT 准确率几乎不降，而 ICL 和 prompting 掉得很明显。

> ⚠ 不一致：课件把 ToolkenGPT 标为 Hao et al., 2024；论文发表在 NeurIPS 2023（[arXiv:2305.11554](https://arxiv.org/abs/2305.11554)）。

### 5. 扩展到大量工具：ToolLLM 与 Gorilla（p.36–45）

**5.1 ToolLLM（p.37–38）**

- 微调 LLaMA 得到 ToolLLaMA，并配一个神经 **API 检索器**，为每条指令推荐合适的 API。
- p.38 的流程图：从 RapidAPI 收集 API → 用 ChatGPT 生成指令（附相关 API）→ 用 ChatGPT 标注解题路径 → 得到 ToolBench 数据集 → SFT 训练 ToolLLaMA；推理时由 API 检索器取回 API，ToolLLaMA 多轮调用 RapidAPI 后给出最终答案，用 ToolEval 评测。

**5.2 幻觉问题与 Gorilla（p.39–44）**

- p.39 例子：提示 “帮我在 Torch Hub 上找一个把录音转成文字的 API”。GPT-4 编出了不存在的模型（幻觉），Claude 用错了库，Gorilla 给出了正确的 `torch.hub.load('snakers4/silero-models', 'silero_stt')`。
- p.40 Gorilla（Patil et al., 2023）的整体流程：
  - 数据整理：1,645 个 API 调用，其中 Torch Hub 94 个（全部）、TensorFlow Hub 626 个（全部）、HuggingFace 925 个（每个领域取前 20）；
  - 用 GPT-4 在上下文示例下做 self-instruct，生成 16,450 对（指令，API）；
  - 用这些数据训练 Gorilla-7B；推理时可零样本，也可先从 API 数据库检索文档再生成。
- p.41 数据：来源是 HuggingFace Model Hub、PyTorch Hub、TensorFlow Hub；每个 API 用 JSON 记录 {domain, framework, functionality, api_name, api_call, api_arguments, environment_requirements, example_code, performance, description}；用 GPT-4 生成合成指令数据。
- p.42 **Retrieval-Aware Training（RAT）**：微调时让模型学会使用或忽略检索上下文；在指令微调数据里**同时放入正确和错误的检索结果**，使模型对低质量检索更鲁棒。
- p.43 **AST 子树匹配**：把生成的调用（例如 `torch.hub.load('pytorch/vision:v0.10.0', 'densenet121', pretrained=True)`）解析成一棵 AST，检查它是否是 API 库中某个调用树的子树。匹配上的算正确；对不上任何已知 API 的算幻觉。
- p.44 结果（配 GPT 检索器时的准确率）：

| | LLaMA | GPT-3.5 | GPT-4 | Claude | Gorilla |
| --- | --- | --- | --- | --- | --- |
| Torch Hub | 14.51 | 60.21 | 59.13 | 60.21 | 61.82 |
| HuggingFace | 10.17 | 47.34 | 44.57 | 41.37 | 47.45 |
| TensorFlow Hub | 15.62 | 65.59 | 43.94 | 55.62 | 64.96 |

  下排散点图（准确率 vs 幻觉率）分零样本、BM25 检索、GPT 检索、oracle 检索四种设置：零样本时 Gorilla 明显在 “高准确、低幻觉” 一角；检索质量越好，各模型都往这一角靠。注意 TensorFlow Hub 上 GPT-3.5（65.59）略高于 Gorilla（64.96），并不是每一格都是 Gorilla 最好。

**5.3 四种方法对比（p.45）**

| | Toolformer | ToolkenGPT | ToolLLM | Gorilla |
| --- | --- | --- | --- | --- |
| 工具调用的形式 | 文本 | 一个新 token | ReAct 风格轨迹 | 文本（API 调用代码） |
| 训练的部分 | 整个模型（GPT-J 6B） | 只有嵌入 | 整个模型（LLaMA 7B） | 整个模型（LLaMA 7B） |
| 标注来源 | 自监督 | 真值或合成调用 | ChatGPT 轨迹 | GPT-4 self-instruct |
| 学 “何时调用” | 损失过滤 | 嵌入 | 微调 | 微调 |
| 学 “调用什么” | 微调 | 上下文学习 | 微调 | 微调 |
| 规模 | 5 个工具 | 234 个工具 | 16k 个 API | 1.6k 个 API |

### 6. 标准接口：REST、function calling、MCP（p.46–56）

**6.1 为什么要标准接口（p.47）**

- 两条路：**改模型去适应工具**（Toolformer、ToolkenGPT、Gorilla：每来一个新 API 就要再训练一次），或者**改工具的描述方式，让任何模型都能用**（REST、function calling、MCP：运行时给一份 schema，而不是逐个 API 微调）。

**6.2 三代接口（p.48）**

| | REST API | Function calling | MCP |
| --- | --- | --- | --- |
| 面向 | 人 | 模型 | 生态 |
| 形态 | 端点 + 文档 | 每个工具一份 JSON Schema | 一个协议，任何客户端 |
| 鉴权 / 分发 | 每个服务单独鉴权；LLM 得读文档、手写请求 | 模型输出名字 + 参数；harness 校验并分发 | server 暴露 tools、resources、prompts；运行时发现 |
| 契约 | 没有机器可读的契约 | schema 写在各自代码库里 | 写一次，在多个 host 之间复用 |
| 例子 | `GET /v1/weather?city=SF` | `{"name":"get_weather","arguments":{"city":"SF"}}` | `tools/list` → `tools/call` |

- p.49 REST：`GET https://api.weather.com/v1/current?city=Stanford` → `200 {"temp_f": 74, "conditions": "sunny"}`；四个动词 GET 读、POST 建、PUT 改、DELETE 删。**局限**：模型必须知道 URL、参数名和返回格式。
- p.50 Function calling：工具 schema 里写 `name`、`description`、`parameters`（JSON Schema：类型、属性、必填项）；模型输出一个 `tool_call`（名字 + 参数），执行结果再交回模型。**局限**：为一家 API 写的工具，换到另一家要重写。

**6.3 MCP（p.51–54）**

- p.51：MCP 是一个标准化协议，一边连 AI 应用（聊天界面如 Claude Desktop、LibreChat；IDE 和代码编辑器如 Claude Code、Goose；其他 AI 应用），一边连数据源和工具（数据与文件系统如 PostgreSQL、SQLite、GDrive；开发工具如 Git、Sentry；效率工具如 Slack、Google Maps），双向传数据。
- p.52 架构：**MCP host**（AI 应用）里有多个 **MCP client**，每个 client 与一个 **MCP server** 保持一条专用连接；server 可以在本地（文件系统、数据库），也可以在远程（例如 Sentry）。
- p.53 **工具发现 `tools/list`**：JSON-RPC 2.0 请求，相当于问 “你有哪些工具？”。server 返回工具列表，每个工具有 `name`、`title`、`description` 和 JSON 格式的 `inputSchema`（例如 `weather_current` 需要 `location`，`units` 取 metric / imperial）。课件示例的返回里还带一个 `ttlMs: 300000`。
- p.54 **工具执行 `tools/call`**：`name` 选一个已列出的工具，`arguments` 按它的 `inputSchema` 填写；返回一个 `content` 数组（例如一段 `text`：“斯坦福当前 68°F，局部多云……”），由 host 交回 LLM。

> ⚠ 不一致：p.53 示例返回中的 `ttlMs` 字段，在本讲指定阅读的 MCP 规范 2025-06-18 版（以及 2025-11-25 版）的 tools 页面里都没有，只在规范的 draft 版本里出现（2026-12-09 查看）。按正式版本实现时不要依赖这个字段。

**6.4 FastMCP 示例（p.55–56）**

- p.55 把课程 LMS 的 REST API 直接转成 MCP 工具：用 `FastMCP.from_openapi(openapi_spec=spec, client=api, name="Course MCP")`，读 LMS 的 `/openapi.json`，自动生成 `list_assignments`（GET /assignments）、`get_submissions`（GET /submissions）、`post_grade`（POST /grade）三个工具。
- p.56 **入站与出站鉴权要分开**：
  - 出站（server → LMS）：server 用环境变量里的 `LMS_TOKEN` 作为 Bearer token 调 LMS；
  - 入站（agent → server）：用 `StaticTokenVerifier` 校验 agent 持有的 `AGENT_TOKEN`，映射成 `client_id: "ta-agent"`；
  - 然后 `mcp.run(transport="http", port=8001)`。
  - 要点：agent 拿到的凭证只能调用 MCP server，拿不到 LMS 的凭证。

### 7. 评测工具使用（p.57–68）

**7.1 BFCL（p.58–60）**

- p.58 排行榜快照（2025 年 11 月）：前五名依次是 Claude-Opus-4.5（总分 77.47）、Claude-Sonnet-4.5（73.24）、Gemini-3-Pro-Preview（72.51）、GLM-4.6（72.38）、Grok-4.1-fast-reasoning（69.57）。表格还分 Agentic（网页搜索、记忆）、多轮、单轮（non-live AST、live AST）各列，并列出跑一遍的成本（Gemini-3-Pro-Preview 298.47 美元，GLM-4.6 只有 4.64 美元）。
- p.59 BFCL 是全面评测 LLM 调用函数（即工具调用）能力的框架：
  - 评测方式：基于 AST 的离线评测；真实执行函数的评测；针对多步、多轮调用的**基于状态**的评测。
  - 数据：来自真实用例，建立了函数调用的分类体系，覆盖 Python、C++、Java、SQL 等，并测试**相关性与不相关性**（给出的函数里没有一个和用户问题相关）。
- p.60 三类例子：
  - 多函数：问 2 + 3，给 `add` 和 `mult`，应选 `add(a=2, b=3)`；
  - 并行函数：问 (2+3) 和 (4+5)，应同时发出两次 `add`；
  - 相关性检测：问 2 × 3，只给 `add`，应报错说 “请求的是乘法，但只有加法可用”，而不是硬调 `add`。

**7.2 ToolBench / ToolLLM（p.61–62）**

- 从 RapidAPI 爬了 6,000 多个真实 API，围绕它们整理真实的人类指令。
- p.62 的图：RapidAPI 的层级是类别 → 工具 → API，每个 API 有文档（名称、描述、必填 / 可选参数、代码片段、示例返回）。指令分三类：**单工具指令**、**同类别多工具指令**、**同集合多工具指令**；做法是采样若干 API 和文档，交给 ChatGPT 生成指令和相关 API。

> ⚠ 不一致：p.61 写 “爬取 6000+ 个真实 API”，而 p.37 与 p.61 的标题都写 16k。ToolLLM 论文的口径是：先从 RapidAPI 收集 10,853 个工具（53,190 个 API），过滤后保留 3,451 个工具、共 16,464 个 API，覆盖 49 个类别（[arXiv:2307.16789](https://arxiv.org/abs/2307.16789)）。课件的 “6000+” 与论文里的任何一个数都对不上，引用时以论文为准。

**7.3 τ-bench（p.63–66）**

- p.63 设置（Yao et al., 2024）：
  - **工具**：例如 `get_user_details`、`book_reservation`、`cancel_reservation`、`update_reservation_flights`；
  - **agent**：系统 prompt 里写着领域政策（例如 “基础经济舱不能改签”“预订 24 小时后不能取消”）；
  - **用户**：由 LLM 模拟，系统 prompt 里写着用户身份与意图（例如想把下一次的航班改到另一个城市，不行就取消并重新预订）。
  - 示例轨迹：用户要改签 → agent 读数据库，发现是基础经济舱、不能改，但在 24 小时内可以取消 → 用户同意取消 → agent 写数据库。
- p.64 **pass^k 奖励可靠性与一致性**：每个任务跑 n 次，其中 c 次成功：
  - pass^k = E_task[ C(c, k) / C(n, k) ]：随机抽 k 次**全部成功**的概率；
  - pass@k = 1 − E_task[ C(n−c, k) / C(n, k) ]：随机抽 k 次**至少一次成功**的概率。
  - 规模：τ-retail 有 500 个用户、50 种商品、1,000 个订单，7 个写工具、8 个非写工具，115 个任务；τ-airline 有 500 个用户、300 个航班、2,000 个预订，6 个写工具、7 个非写工具，50 个任务。
- p.65 结果（pass^1，function calling 方式，Llama-3 用文本 ReAct）：gpt-4o 最好，retail 61.2、airline 35.2、平均 48.2；claude-3-opus 平均 39.5；gemini-1.5-pro 平均 17.9；meta-llama-3-70B 平均 14.6。retail 上 FC 方式普遍优于 ReAct 和 Act。随 k 增大，pass^k 持续下降（gpt-4o 从约 60% 降到 k=8 时约 25%），而 pass@k 上升：**能做到一次，不等于每次都能做到**。
- p.66 τ-bench 的演进（课件截图的时间线）：
  - 2024 年 6 月 τ-bench：零售、航空两个领域，模拟用户 + 可验证的数据库结果 + pass^k；
  - 2025 年 6 月 τ²-bench：**双控制**，用户也能对环境动手，agent 要引导用户完成只有用户能做的步骤；新增电信领域；
  - 2026 年 2 月：审核并修正零售、航空两个领域 50 多个任务（错误的预期动作、含糊指令、不可能满足的约束）；
  - 2026 年 3 月 τ-knowledge：知识密集型任务，在约 700 篇文档的知识库上检索并结合政策推理，新增银行领域；
  - 2026 年 3 月 τ-voice：实时全双工语音，有打断、口音和背景噪声。

**7.4 失败模式（p.67）**

| 单次调用 | 多步链 | 对话 |
| --- | --- | --- |
| 选择：选错工具，或者根本不需要工具时调用 | 顺序：跳过前置调用，或顺序错误 | 政策：在规则不允许的地方采取行动 |
| 参数：编造字段、类型或单位错误 | 恢复：失败后反复重试同一个调用，而不是退一步 | 交互：自行假设，而不是去问用户 |
| 幻觉工具：调用不存在的 API | 不确定性：这次通过，重试就失败（pass^k） | |

**7.5 总结（p.68）**

- 为什么要工具：模型训练时没见过、或者够不着的东西。
- Toolformer：LM 自己学会调用哪个 API、何时调用、用什么参数。
- Gorilla：在 1.6k 个 API 上训练；用 AST 匹配度量幻觉。
- REST / function calling / MCP：从手写请求到 `tools/list`、`tools/call`。
- BFCL / ToolBench / τ-bench：分别对应单次调用、多步链、工具–agent–用户三方交互。
- 失败模式：选错工具、编造参数、顺序错误。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　Toolformer 构造训练数据的三步（p.24–28）

```mermaid
flowchart LR
    X["原始文本 x"] --> S["1 采样：在 pᵢ > τₛ 的位置<br/>生成候选调用 cᵢ¹…cᵢᵐ"]
    S --> E["2 执行：调用 API<br/>得到结果 rᵢ"]
    E --> F{"3 过滤：<br/>min(L_A, L_B) − L_C ≥ τ_f ?"}
    F -- "是" --> K["保留：把 [API(args) → rᵢ] 插回文本"]
    F -- "否" --> D["丢弃"]
    K --> FT["在增强数据上微调 GPT-J"]
```

### 图 2　ToolkenGPT 的推理流程（p.33）

```mermaid
flowchart LR
    R["推理模式：逐 token 生成"] --> P{"下一个 token<br/>是 toolken？"}
    P -- "否：普通词" --> R
    P -- "是" --> T["切到工具模式 prompt<br/>（含 [tool](args) 示范）"]
    T --> A["上下文学习补全参数"]
    A --> X["执行工具"]
    X --> B["返回值写回上下文"]
    B --> R
```

### 图 3　三代标准接口（p.48–54）

```mermaid
flowchart TB
    subgraph REST["REST：面向人"]
        R1["读文档"] --> R2["手写 HTTP 请求"]
    end
    subgraph FC["Function calling：面向模型"]
        F1["JSON Schema"] --> F2["模型输出 name + arguments"] --> F3["harness 校验并分发"]
    end
    subgraph MCP["MCP：面向生态"]
        M1["tools/list 运行时发现"] --> M2["tools/call 执行"] --> M3["content 数组交回 LLM"]
    end
    REST --> FC --> MCP
```

### 图 4　MCP 的 host / client / server 与鉴权（p.52、p.56）

```mermaid
flowchart LR
    subgraph H["MCP host（AI 应用）"]
        C1["client 1"]
        C2["client 2"]
        C3["client 3"]
    end
    C1 --- S1["server A：本地文件系统"]
    C2 --- S2["server B：本地数据库"]
    C3 -- "入站：AGENT_TOKEN" --> S3["Course MCP server（远程）"]
    S3 -- "出站：LMS_TOKEN" --> LMS[("LMS REST API")]
```

### 图 5　pass^k 与 pass@k（p.64–65）

```mermaid
flowchart LR
    N["每个任务跑 n 次<br/>c 次成功"] --> K["随机抽 k 次"]
    K --> A["pass^k：k 次全部成功<br/>E[C(c,k)/C(n,k)]<br/>k 越大越低：衡量可靠性"]
    K --> B["pass@k：至少 1 次成功<br/>1 − E[C(n−c,k)/C(n,k)]<br/>k 越大越高：衡量能力上限"]
```

## 重点 / 易错点

1. **上下文窗口大不等于用得好**：相关文档在中间时准确率最低（p.6），RAG 在 10–20 篇后饱和（p.7）。多检索不如检索准、排得好。
2. **引用也会幻觉**：生成式搜索引擎的引用精确率约 75%、召回约 52%（p.9），而用户觉得它们很好用。
3. **工具的定义**：外部运行的程序 + 函数接口 + LM 生成调用和参数（p.18）。这三点缺一不可。
4. **Toolformer 的过滤判据**：比较的是 “调用并给结果” 与 “不调用” 和 “调用但不给结果” 两者中**较小**的损失（p.27–28），确保有用的是结果本身，而不是调用文本。
5. **ToolkenGPT 只训练 toolken 嵌入**，LM 冻结；参数由上下文学习填（p.33–34）。
6. **Gorilla 的 RAT**：训练时故意混入错误检索，让模型学会在检索不可靠时忽略它（p.42）。
7. **AST 匹配衡量的是幻觉**，不是语义正确；它只能判断调用是否对应一个真实存在的 API 和参数组合（p.43）。
8. **标准接口的思路转变**：从 “每个新 API 都要训练” 变成 “运行时读 schema”（p.47）。
9. **MCP 里一个 client 对应一个 server**，host 管理多个 client（p.52）。
10. **鉴权分入站和出站**：agent 只持有调 MCP server 的令牌，下游系统的令牌留在 server 端（p.56）。
11. **相关性检测**：没有合适的工具时，正确行为是拒绝或报错，而不是硬调（p.60）。
12. **pass^k ≠ pass@k**：前者 k 越大越低，衡量可靠性；后者 k 越大越高，衡量上限（p.64–65）。

## 讨论与思考题

1. p.6 中文档放在中间时准确率甚至低于闭卷。对你的 agent 而言，这意味着上下文应该怎样排序？
2. 如果要把 “用户的日历” 做成工具，按 p.17 的分类它属于哪一类？会有哪些隐私问题？
3. Toolformer 的有用度为什么取 min(L_A, L_B) 而不是只用 L_A？如果只用 L_A 会保留下哪类不该保留的调用？
4. ToolkenGPT 新增一个工具只需要学一个嵌入。和 function calling 只需要写一份 schema 相比，各自的优劣是什么？
5. Gorilla 在 TensorFlow Hub 上并不总是最好（p.44）。微调专用模型和 “通用模型 + 好的检索” 之间，你会怎么选？
6. 用 FastMCP 从 OpenAPI 自动生成工具（p.55）很方便。自动生成的工具描述可能有哪些问题，会怎样影响模型选工具？
7. 设计一个 MCP server 时，哪些操作应该需要额外确认？参考 p.49 里的 GET / POST / PUT / DELETE。
8. τ-bench 用数据库终态评分。为什么它比检查对话文本更可靠？有没有它评不到的失败？
9. 一个 agent 的 pass^1 是 60%，pass^8 是 25%。如果它要上线处理退款，你会怎样改进或限制它？
10. 拿 p.67 的失败表检查你在 HW1 里写的 harness：每一类失败，你的代码在哪里拦截？

## 延伸阅读与资源

**官方指定阅读**

- Schick et al. *Toolformer: Language Models Can Teach Themselves to Use Tools*. NeurIPS (2023). [arXiv:2302.04761](https://arxiv.org/abs/2302.04761)
- Patil et al. *Gorilla: Large Language Model Connected with Massive APIs*. NeurIPS (2024). [arXiv:2305.15334](https://arxiv.org/abs/2305.15334)
- *Model Context Protocol Specification*, revision 2025-06-18. [规范](https://modelcontextprotocol.io/specification/2025-06-18)

**课件中出现的论文与资料**

- Liu et al. *Lost in the Middle: How Language Models Use Long Contexts*（p.6–7）. [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- Liu, Zhang & Liang. *Evaluating Verifiability in Generative Search Engines*（p.9）. [arXiv:2304.09848](https://arxiv.org/abs/2304.09848)
- gkamradt. *Needle In A Haystack*（p.11–12）. [GitHub](https://github.com/gkamradt/needle-in-a-haystack)
- Dziri et al. *Faith and Fate: Limits of Transformers on Compositionality*（p.16）. [arXiv:2305.18654](https://arxiv.org/abs/2305.18654)
- Wang et al. *What Are Tools Anyway? A Survey from the Language Model Perspective*（p.18–19）. [arXiv:2403.15452](https://arxiv.org/abs/2403.15452)
- Hao et al. *ToolkenGPT: Augmenting Frozen Language Models with Massive Tools via Tool Embeddings*（p.32–35）. [arXiv:2305.11554](https://arxiv.org/abs/2305.11554)
- Qin et al. *ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs*（p.37–38、p.61–62）. [arXiv:2307.16789](https://arxiv.org/abs/2307.16789) · [ToolBench](https://github.com/OpenBMB/ToolBench)
- Patil et al. *The Berkeley Function Calling Leaderboard (BFCL)*（p.58–60）. [排行榜](https://gorilla.cs.berkeley.edu/leaderboard.html)
- Yao et al. *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains*（p.63–65）. [arXiv:2406.12045](https://arxiv.org/abs/2406.12045)
- FastMCP 文档：[OpenAPI 集成](https://gofastmcp.com/integrations/openapi)（p.55）· [Token verification](https://gofastmcp.com/servers/auth/token-verification)（p.56）

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf) · [视频](https://youtu.be/s0S38lz6O7M)

## 与项目的联系

- **对应作业**：HW1（Build an Agentic Harness）当天发布（p.2）。harness 的核心就是工具调用循环：给模型工具 schema、解析它的调用、校验参数、执行、把结果交回（补充：这里是基于讲次内容的联系，课件本讲没有展开 HW1 的要求）。
- **对应课程项目**：提案 10 月 9 日截止（p.2）。如果项目涉及工具，p.67 的失败表可以直接作为错误分析的分类框架；用 pass^k 报告可靠性，而不是只报一次成功。
- **工程检查清单**：
  - 每个工具写清楚 `name`、`description` 和完整的 JSON Schema（类型、必填项、枚举），执行前先校验参数。
  - 没有合适工具时让模型可以拒绝或追问，并在评测里加入不相关的请求（参考 BFCL 的相关性检测）。
  - 工具多时先做工具检索，不要把几百个 schema 一次塞进上下文（ToolLLM 的 API 检索器、Gorilla 的检索）。
  - 写操作和读操作分开，对不可逆操作加确认或政策检查（参考 τ-bench 的领域政策）。
  - MCP server 的入站、出站凭证分开管理，凭证放环境变量，不交给模型。
  - 同一任务多跑几次，报告 pass^k；失败按单次调用 / 多步链 / 对话三层归类。
- **与相邻讲次的接口**：[L02](./lecture-02.md) 的结构化输出与约束解码；[L03](./lecture-03.md) 的检索（搜索就是一种工具，RAG 的问题在 p.4 收尾）；框架与编排（[L05](./lecture-05.md)）；评测（[L13](./lecture-13.md)、[L15](./lecture-15.md)，τ-bench 与 pass^k 会再出现）；安全与 prompt injection（[L17](./lecture-17.md)）。
