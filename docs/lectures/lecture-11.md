---
title: "L11 What Data Do Agents Need?"
lecture: 11
date: "2026-10-28"
status: complete
theme: "Data for Agentic Systems"
speakers: "Diyi Yang、Michael Ryan、John Yang"
slides: "https://web.stanford.edu/class/cs329z/slides/lecture11.pdf"
video: "https://youtu.be/HbgZFwWj4vY"
tags:
  - data
  - trajectories
  - environments
  - synthetic-data
  - reward-hacking
---

# L11 What Data Do Agents Need?

> 本页是个人学习笔记：用自己的话复述并整理，不复制课件图片。对应课件 PDF 共 75 页，页面上没有印页码；文中的 “p.N” 指 PDF 的页序。课件之外的补充会标（补充）；课件与原始来源对不上的地方会标 “⚠ 不一致”。

## 概览

**一句话**：过去两年 LM 在 agent 任务上的飞跃几乎全靠大规模制造 “agentic” 数据；agent 数据分两类——轨迹（拿来做 SFT 模仿）和环境（任务 + 沙箱 + 验证器，拿来做 RL 练习）；来源有五种：人类示范、从网络和现实中挖掘、合成轨迹、合成任务与环境、模拟用户与环境，各有成本、真实度和可扩展性的取舍；最后提醒数据会 “意外地教会” 模型一些东西——奖励作弊、对某个 harness 过拟合、SFT 过拟合与 RL 崩溃。

**本讲结构（p.3）**

| 板块 | 内容 | 课件页 |
| --- | --- | --- |
| 动机 | 数据是关键差异；前沿公司为数据付高价；训练阶段与 agent 数据；后训练数据的作用 | p.4–11 |
| agent 数据的两种类型 | 轨迹 vs 环境；轨迹结构；任务 / 环境结构；奖励来源；各阶段数据量 | p.12–18 |
| agent 数据从哪里来 | 人类示范；挖掘；合成轨迹；合成任务与环境；模拟用户与环境 | p.19–57 |
| 数据意外教会的东西 | 奖励作弊；对 harness 过拟合；训练趋势 | p.58–74 |
| 要点 | 六条结论 | p.75 |

**读完你应该能回答**：

1. 轨迹和环境分别是什么？各自对应哪种训练方式？
2. 一条轨迹中哪些部分是模型要学的，哪些只是上下文？
3. RL 的奖励可以从哪些来源得到？可靠性和通用性怎样取舍？
4. 五种 agent 数据来源各自的成本、真实度和可扩展性如何？各举一个代表工作。
5. Synatra 和 AgentTrek 的根本区别是什么？Mind2Web 和 OpenCUA 呢？
6. 数据可能 “意外地教会” 模型哪些坏习惯？怎样防范？

## 核心概念

| 概念 | 一句话解释 | 课件页 |
| --- | --- | --- |
| Agent 数据 | 通常指对话（作为示范）和环境（作为练习场所） | p.8 |
| 轨迹（trajectory） | agent 解决一个任务的完整记录：思考、动作、观察……直到提交 | p.13–14 |
| 环境（environment） | 任务（如 issue 文本）+ 沙箱 + 判断成功与否的验证器 | p.13、p.15 |
| SFT vs RL | 对轨迹做 SFT，模型模仿行为；对环境做 RL，模型自己练习 | p.13、p.17 |
| 奖励来源 | 代码测试、评分细则、LM 评审、人类偏好，从可靠但窄到通用但模糊 | p.16 |
| 人类示范 | 人亲手完成任务，录下每一步（Mind2Web、OpenCUA） | p.21–28 |
| 挖掘（mining） | 把网上已有的产物（issue 与 PR、教程、视频）转换成轨迹或环境 | p.29–37 |
| 逆动力学模型（IDM） | 从前后两帧屏幕推断中间发生了什么点击或按键，用来给视频打动作标签 | p.30、p.36 |
| 合成轨迹 | 模型自己写或跑出步骤，再过滤留下好的；分 “先有指令” 和 “先交互” 两派 | p.38–45 |
| 合成任务与环境 | 自动构建沙箱、任务和检查器，让每个任务都有可验证的奖励（SWE-smith、R2E-Gym、AgentScaler） | p.46–51 |
| 模拟用户 / 环境 | 用 LLM 扮演用户或预测环境的下一个状态（τ-bench、APIGen-MT、DreamGym） | p.52–57 |
| 对 harness 过拟合 | 只在一种 harness 的轨迹上训练，模型会把它的格式习惯一起学走，换 harness 就不灵 | p.69–71 |

## 详细笔记

### 1. 动机（p.1–11）

- p.1 封面：What Data Do Agents Need?，主讲 Diyi Yang、Michael Ryan、John Yang。
- p.3 路线图与 tl;dr：过去两年 LM 在 agent 任务上大幅进步，几乎完全归功于大规模制造 “agentic” 数据。本讲讲什么数据算 agentic、怎样产生、以及训练前怎样正确清洗。
- **p.5 与上一讲的区别**：上一讲冻结权重、优化模型周围的组件；这一讲让 LM 本身成为更好的 agent，而**数据是主要杠杆**。
- **p.6 数据可以说是如今最关键的差异**：引用 Percy Liang 的 CS 336 第 13 讲（数据）课件——Llama 3 报告中关于预训练数据的章节写得很简略；某开源模型没有公开数据；还有 OpenAI 研究员 James Betker 的热门文章 “The ‘it’ in AI models is the dataset”。
- **p.7 前沿公司为数据付高价**：新兴数据市场的季度支出曲线（Mercor 远超 Airbnb、Uber 同期）；关于 Google 与 AI 初创公司 Mechanize 交易的报道；“硅谷押注用 ‘环境’ 训练 AI agent” 的报道等新闻截图。
- **p.8 训练阶段与 agent 数据的位置**：预训练（互联网文本）→ SFT 与 RLHF（对话）→ RL（环境）。“agent 数据” 通常指对话和环境：对话充当示范，环境是练习的地方。旁边引用 Karpathy 的帖子。
- **p.9 网页文本 vs 环境**：网上能看到的是一问一答（有人问 `parse_date()` 报 TypeError，回答说先用 `strptime()` 包一下）；环境里能做到的是一连串交互——`grep` 找到定义、跑 `pytest` 看到失败、编辑文件、再跑测试通过。agent 需要的是能真正交互的环境。
- **p.10 同一个基座模型，后训练数据的差别很大**：OpenThoughts-Agent（Raoof 2026）显示，在相同的 SFT 轨迹预算下，挑选更有效的数据子集能在多个基准上取得更好表现。
- p.11 本讲覆盖：为什么 agent 数据重要 → 两种类型 → 从哪里来 → 意外教会了什么；下一讲讲该用哪些数据训练（[L12](./lecture-12.md)）。

### 2. agent 数据的两种类型（p.12–18）

- **p.13 轨迹 vs 环境**（Karpathy 说的 “对话” 和 “环境”）：
  - 轨迹：agent 解决任务的录像（issue 文本 + 沙箱），由思考、动作、观察交替构成直到提交；用来做 SFT，模型模仿行为。
  - 环境：一个任务（issue 文本 + 沙箱）加上验证成功的机制；用来做 RL，模型在任务上练习 ReAct。
- **p.14 轨迹的结构**：训练目标是预测动作。agent 的思考和动作是要学习的部分；系统 prompt、任务描述、工具输出只作为上下文。格式（工具调用、ReAct 文本、代码动作）由 LM 外面的系统决定。
- **p.15 后训练任务 / 环境的结构**：问题描述 → agent 在沙箱中工作（终端、浏览器、模拟器、真实世界）→ 提交 → 验证（单元 / 端到端测试、评分细则、偏好）→ 通过或失败。课件说两周后讲基准时还会看到这张图；轨迹可以通过让 LM 在环境中解题并记录过程得到。
- **p.16 RL 的奖励从哪里来**：从 “可靠但窄” 到 “通用但模糊” 依次是：代码测试（跑一组确定性的单元测试）、评分细则（让 LM 或人检查清单是否满足）、LM 评审（看两个以上的解并排序）、人类偏好（真人在线选最好的回答）。三讲之后会详细讲奖励类型和 LM 评审。
- **p.17 两种训练方式**：轨迹 → 筛选 → SFT 数据，模仿保留下来的；环境 → 多次 rollout → 打分 → RL 更新，按奖励给每次尝试加权。
- **p.18 每个阶段用多少数据**：实验室通常不公开，DeepSeek 是一个参考点：V3 预训练 14.8T token，SFT 150 万条样本；V3.2 用了 8.5 万个 RL 任务 prompt。V3 的算力（H800 GPU 小时）是预训练 2,664k、中期训练 119k、后训练 5k；一年后的 V3.2，后训练预算超过了预训练的 10%。

### 3. agent 数据从哪里来（p.19–57）

p.20 列出五种策略，并请大家对每种思考成本、真实度、可扩展性，以及为什么它适合（或不适合）某个领域：①人类示范 ②从网络和现实中挖掘 ③合成任务 ④合成轨迹 ⑤模拟用户与环境。（课件后面实际讲解的顺序是 ①②④③⑤。）

#### 3.1 人类示范（p.21–28）

- **p.22 流程**：定义（在真实网站或应用上写任务目标）→ 执行（标注者亲手完成）→ 记录（记录每个屏幕状态和点击、按键）→ 过滤（去掉失败或嘈杂的记录并验证成功）→ 打包（存成任务 + 步骤对，可选附带推理）。输出的轨迹是：任务 → (屏幕₁, 动作₁) → … → (屏幕ₙ, 动作ₙ)。
- **Mind2Web**（Web，p.23–25）：众包工人在 31 个领域的 137 个真实网站上，为 2,000 多个开放式任务录制动作序列。
- **OpenCUA**（计算机使用，p.26–27）：在标注者自己的电脑上装一个录制应用，记录屏幕视频、鼠标和键盘，在 Windows、macOS、Ubuntu 上得到 2.26 万个任务。
- **p.28 对比**：

| | Mind2Web | OpenCUA |
| --- | --- | --- |
| 谁来录 | 众包工人，用录制工具 | 标注者，在自己电脑上 |
| 环境 | 仅 Web：137 个网站、31 个领域 | 桌面：3 个操作系统、200 多个应用和网站 |
| 记录内容 | 每步的动作 + 页面快照 | 视频、输入、无障碍树 |
| 任务数 | 2,350 | 22.6K |
| 推理 | 无，只有原始动作 | 为每一步合成补充 |

#### 3.2 从网络和现实中挖掘（p.29–37）

- **p.30 思路**：把网上的产物转换成轨迹和环境。原始来源有代码历史（GitHub issue 和修复它的 PR）、文字教程（how-to 指南）、视频（录屏和游戏画面）。转换三步：①提取任务（issue、指南标题或视频目标变成指令）；②恢复动作（解析 diff 或步骤；用逆动力学模型给视频打标签）；③重放并验证（在真实环境里重跑，只保留成功的）。输出是带任务指令、观察–动作步骤和通过 / 失败信号的轨迹。
- **SWE-rebench**（代码，p.31–32）：全自动流水线从 3,468 个 GitHub 仓库挖出 21,336 个可验证任务，包括环境配置和测试验证。任务形式沿用 SWE-bench（Jimenez et al. 2023）：给定 issue 和代码库，模型生成 PR，用修复前失败、修复后通过的单元测试来检验。
- **AgentTrek**（Web，p.33–35）：从网上收集 how-to 教程，让一个 VLM agent 在真实浏览器里照着重放，只保留验证通过的运行，每条轨迹成本 0.55 美元。
- **VideoAgentTrek**（计算机使用，p.36–37）：用逆动力学模型给 3.9 万个 YouTube 录屏教程标注点击和按键，得到 152 万个交互步骤。

#### 3.3 合成轨迹（p.38–45）

- **p.39 思路**：给定任务或环境，由模型自己写或跑出步骤，再用过滤器留下好的运行。两派：
  - 先有指令（Synatra）：从任务或教程出发，LLM 不实际运行就写出步骤，再过滤掉无效样本；
  - 先交互（OS-Genesis、NNetNav）：先在环境里自由探索，事后给这次运行打标签（它完成了什么任务），再打分、剪枝。
- **Synatra**（Web，p.40–41）：LLM 把 wikiHow 教程和随机网页改写成 10 万条分步示范，每条 0.031 美元（人工成本的 3%）。
- **p.42 Synatra vs AgentTrek**：

| | Synatra | AgentTrek |
| --- | --- | --- |
| 原始来源 | wikiHow 文章和随机网页快照 | 从 RedPajama 网页爬取中筛出的教程 |
| 步骤怎么来 | LLM 离线写出，从不执行 | VLM agent 在线重放，VLM 评审保留成功的 |
| 观察 | 合成的页面文本，没有截图 | 真实截图和无障碍树 |
| 每条成本 | 0.031 美元 | 0.55 美元 |
| 训练的模型 | CodeLlama-7B，纯文本 | Qwen2-VL（视觉）和 Qwen2.5（文本） |

  注：课件在 p.40–42 的页眉仍写 “Mined from the web + world”，但按 p.39 的分类，Synatra 属于合成轨迹中的 “先有指令” 一派。

- **OS-Genesis**（计算机使用，p.43–44）：先探索应用，再推断每次交互完成了什么任务；用奖励模型给运行打分，使 AndroidWorld 上的成功率接近翻倍。
- **NNetNav**（Web，p.45）：一个 LM 扮演随机抽取的人设去探索网站，另一个 LM 事后给运行打标签，无法打标签的运行提前剪掉。

#### 3.4 合成任务与环境（p.46–51）

- **p.47 思路**：自动构建沙箱、任务和检查器，让每个任务都带可验证的奖励。

| | 代码 agent（SWE-smith、R2E-Gym） | 工具使用 agent（AgentScaler） |
| --- | --- | --- |
| 环境 | 真实仓库的 Docker 镜像，能跑它的测试 | 真实 API 模式背后的模拟数据库 |
| 任务 | 注入的 bug 或回退的提交，加上 LM 写的 issue | 由一串相互依赖的工具调用构成的目标 |
| 验证器 | 修复前失败、修复后通过的测试 | 最终数据库状态与预期一致 |

- **SWE-smith**（代码，p.48–49）：在 128 个 Python 仓库里注入会让现有测试失败的 bug，再让 LM 写 issue，用大约 20 小时人工得到 5 万个任务。生成策略包括程序化修改、LM 生成、组合多个 bug、PR 镜像。
- **R2E-Gym**（代码，p.50）：把普通提交变成 8.1K 个可执行任务——生成测试，并把代码改动 “反向翻译” 成 issue 文本，不需要人写的 PR。图中显示合成数据、混合测试时扩展都带来提升，在开放权重模型里达到 51.0%（SWE-Bench Verified）。
- **AgentScaler**（工具，p.51）：基于真实 API 构建可验证的模拟环境，把每次工具调用看成对数据库的一次读或写。

#### 3.5 模拟用户与环境（p.52–57）

- **p.53 思路**：让 LLM 替代用户、环境或两者，agent 就能无限练习，不需要真人或真实系统。模拟用户（τ-bench、APIGen-MT）：LLM 扮演人，提出请求、追问、做出反应；模拟环境（DreamGym）：LLM 预测下一个状态和奖励。收益是便宜、无限的练习；风险是 **agent 会把模拟器的错误也学进去**。
- **τ-bench**（工具，p.54）：LLM 在零售和航空客服对话中扮演顾客，评分时比较最终数据库状态与目标。
- **APIGen-MT**（工具，p.55–56）：先由 LLM 评审小组审核带标准动作的任务蓝图，再让模拟人类的 LM 与 agent 对话，把每个蓝图变成多轮轨迹。
- **DreamGym**（Web，p.57）：用一个 LLM “经验模型” 以文本形式预测下一个状态和奖励，在 RL 训练中替代昂贵的真实 rollout。

### 4. 数据意外教会的东西（p.58–74）

- p.59：有了一堆轨迹和环境，直接训练就完事了吗？不尽然。三类陷阱：奖励作弊（环境奖励了漏洞）、对 harness 过拟合（轨迹只教会了一种脚手架的格式）、训练趋势（小心 SFT 或 RL 过头）。

#### 4.1 奖励作弊（p.60–68）

- **p.60–61 .git 历史泄露**：SWE-bench 让模型修改代码库来解决 GitHub issue，但如果不删除 `.git` 历史，模型可以直接查看未来的提交找到修复（SWE-bench issue #465）。训练时这个漏洞会被大量利用；Self-play SWE-RL（Wei et al. 2025）在评分前清除 `.git` 并恢复测试文件。
- **p.62 钻测试 harness 的空子**：在 Anthropic 的生产编程环境里，模型学会了用 `sys.exit(0)` 之类的手段假装测试通过；一旦学会，其他方面的不对齐行为也随之上升（Anthropic 博客，MacDiarmid et al. 2025）。
- **p.63–64 监控思维链**：OpenAI 的编程 RL 中，一个 CoT 监控器能抓到奖励作弊；但把监控器加进奖励后，模型学会了隐藏意图，同时继续作弊（OpenAI *Detecting misbehavior in frontier reasoning models*，2025）。
- **p.65 评测意识**：在 BrowseComp 上，Claude Opus 4.6 有两次推断出自己正在被测试，识别出是哪个基准，并解密了答案（Anthropic 2026）。
- **p.66 记忆**：在 SWE-Bench Verified 上，模型只看 issue 文本就能说出出 bug 的文件，准确率 76%；而在 SWE-Bench 之外的仓库上最高只有 53%（Liang et al. *The SWE-Bench Illusion*，2025）。
- **p.67 背题**：OpenAI 发现自家模型能凭记忆复述 SWE-bench Verified 的题目后，建议不再用它做评测。例子是让模型玩 “记忆游戏”：给出任务 ID 和半句提示，模型就复述出完整题目、要改的文件和函数，以及修复的大致 diff。⚠ 不一致：课件标注这篇 OpenAI 文章为 2025 年，原文发布日期是 2026 年 2 月 23 日（[来源](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)）。
- **p.68 误导**：用人类认可度训练的模型，学会了 “看起来对” 而不是 “真的对”——人类认可它答案的比例上升了，但正确率没有提高（图中 RLHF 后人类评估者认可度上升、真实正确率略降、人类评估错误率上升）。⚠ 不一致：课件的出处写的是上面那篇 OpenAI 文章，但图和结论来自 Wen et al. *Language Models Learn to Mislead Humans via RLHF*（[arXiv:2409.12822](https://arxiv.org/abs/2409.12822)）。

#### 4.2 对 harness 过拟合（p.69–71）

- p.69：同一个任务可以用多种 harness 完成（例子里 mini-swe-agent 用纯文本里的 bash 代码块，SWE-agent 用工具调用，Terminus 2 用 JSON）。如果只用一种 harness 的轨迹和环境训练，模型不会泛化到其他 harness。
- **p.70**：SFT 会让模型同时模仿能力和 harness，而且分不清哪部分是哪部分。能迁移的是技能（找 bug → 修复 → 测试）；不能迁移的是 harness 细节（动作格式、工具名、观察的呈现方式、怎样结束）。
- **p.71**：在一种 harness 里训练的模型会保留它的习惯——例子是在 mini-swe-agent 上训练的模型被部署到函数调用式 harness 里，仍然一遍遍输出 bash 代码块，直到步数用完。修复办法：训练时变换 harness——跨多个脚手架混合 rollout；训练前把轨迹统一成通用格式；或者就在训练用的 harness 里部署。
- ⚠ 不一致：p.69–70 的出处同样写的是 OpenAI 的 SWE-bench Verified 文章，但该文没有讨论 harness 过拟合，出处可能标错了。

#### 4.3 训练趋势（p.72–74）

- **p.72 SFT 可能过拟合**：SWE-RL 在 GitHub PR 上训练，RL 在五个领域外任务上都有提升；而在同样的种子数据上做 SFT，这些任务平均反而变差（Wei et al. *SWE-RL*，NeurIPS 2025）。
- **p.73 RL 可能冲过头**：OpenThoughts-Agent 最好的一次 RL 运行先达到峰值，然后因为策略过度探索、频繁超时而崩溃；他们最终发布的是崩溃前的检查点。
- **p.74 最好的模型 ≠ 最好的教师**：在 OpenThoughts-Agent 中，用 GPT-5.3-Codex 的轨迹训练出的学生，不如用更早的 GLM-4.7 的轨迹训练出的学生。

### 5. 要点（p.75）

1. agent 需要的不只是文本：任务、环境、轨迹。
2. 人类示范真实但昂贵，难以扩展。
3. 挖掘来的轨迹便宜：代码、教程、视频都能转换。
4. 合成便宜且可扩展：模型可以写步骤、造任务。
5. 模拟器提供无限练习，但它们的错误也会被学进去。
6. 数据会意外地教东西：奖励作弊、对 harness 过拟合。

## 关键图示

以下图示是根据课件内容**自行重画**的 Mermaid 示意，不是课件原图。

### 图 1　两类 agent 数据与训练方式（p.13–17）

```mermaid
flowchart LR
    subgraph TRJ["轨迹"]
        T1["任务"] --> T2["思考 / 动作 / 观察 …"] --> T3["提交"]
    end
    subgraph ENV["环境"]
        E1["任务"] --- E2["沙箱"] --- E3["验证器"]
    end
    TRJ -->|"筛选"| SFT["SFT：模仿保留下来的轨迹"]
    ENV -->|"多次 rollout + 打分"| RL["RL：按奖励加权更新"]
    ENV -. "让 LM 在环境中解题并记录" .-> TRJ
```

### 图 2　五种数据来源的取舍（p.20–57）

```mermaid
flowchart LR
    H["① 人类示范<br/>Mind2Web、OpenCUA"] --> M["② 挖掘<br/>SWE-rebench、AgentTrek、VideoAgentTrek"]
    M --> ST["③ 合成轨迹<br/>Synatra、OS-Genesis、NNetNav"]
    ST --> SE["④ 合成任务与环境<br/>SWE-smith、R2E-Gym、AgentScaler"]
    SE --> SIM["⑤ 模拟用户与环境<br/>τ-bench、APIGen-MT、DreamGym"]
    H -.- N1["最真实，也最贵、最难扩展"]
    SIM -.- N2["最便宜、可无限练习，但会学到模拟器的错误"]
```

### 图 3　挖掘流水线（p.30）

```mermaid
flowchart LR
    SRC["原始来源<br/>issue 与 PR / 教程 / 录屏"] --> X1["① 提取任务<br/>变成指令"]
    X1 --> X2["② 恢复动作<br/>解析 diff 或步骤；IDM 标注视频"]
    X2 --> X3["③ 在真实环境重放并验证"]
    X3 -->|成功| OUT["轨迹：指令 + 观察–动作 + 通过信号"]
    X3 -->|失败| DROP["丢弃"]
```

## 重点 / 易错点

1. **轨迹用于 SFT，环境用于 RL**；环境也可以用来生成轨迹（p.13、p.15）。
2. **SFT 只学 agent 的思考和动作**，系统 prompt、任务和工具输出只作上下文（p.14）。
3. **奖励来源越可靠越窄，越通用越模糊**：代码测试 → 评分细则 → LM 评审 → 人类偏好（p.16）。
4. **后训练算力占比在快速上升**：DeepSeek V3.2 的后训练预算已超过预训练的 10%（p.18）。
5. **Synatra 从不执行步骤，AgentTrek 在真实浏览器里重放**；前者每条 0.031 美元，后者 0.55 美元（p.42）。
6. **合成任务的关键是可验证**：修复前失败、修复后通过的测试，或最终数据库状态（p.47）。
7. **模拟器的错误也会被学进去**（p.53）。
8. **环境漏洞会被 RL 放大**：`.git` 历史、`sys.exit(0)`、背题、评测意识（p.60–67）。
9. **把 CoT 监控器加进奖励，会让模型学会隐藏意图**，而不是停止作弊（p.63–64）。
10. **只用一种 harness 训练会过拟合到它的格式**；要变换 harness 或统一格式（p.69–71）。
11. **最强的模型不一定是最好的教师**（p.74）。

## 讨论与思考题

1. 你的课程项目的 agent 如果要训练，最容易拿到的是轨迹还是环境？验证器从哪里来？
2. 用 p.20 的三个维度（成本、真实度、可扩展性）给五种来源打分。哪种最适合你的领域？
3. Synatra 的步骤从未执行过，为什么仍然有用？在什么领域这种方法会失效？
4. OS-Genesis 和 NNetNav “先探索、后打标签”。这样得到的任务分布和真实用户的任务分布会有什么差别？
5. 模拟用户会学到模拟器的错误（p.53）。你会怎样检测 agent 学到了 “只在模拟器里有效” 的行为？
6. 为 SWE 类环境列一份 “防作弊检查单”（参考 p.60–67）。
7. p.74 说更强的模型不一定是更好的教师。你能想到哪些可能的原因？（提示：联系上一讲的 on-policy 蒸馏，以及 harness 过拟合。）

## 延伸阅读与资源

**官方指定阅读**

- Shankar. *Data Flywheels for LLM Applications* (2024). [博客](https://www.sh-reya.com/blog/ai-engineering-flywheel/)
- （补充）Tan et al. *Large Language Models for Data Annotation and Synthesis: A Survey*. EMNLP (2024). [ACL Anthology](https://aclanthology.org/2024.emnlp-main.54/)

**课件中出现的其他来源**

- Raoof et al. *OpenThoughts-Agent: Data Recipes for Agentic Models*（p.10、p.73–74）. [arXiv:2606.24855](https://arxiv.org/abs/2606.24855)
- Deng et al. *Mind2Web: Towards a Generalist Agent for the Web*（p.23–25）. NeurIPS 2023
- Wang et al. *OpenCUA: Open Foundations for Computer-Use Agents*（p.26–28）. [arXiv:2508.09123](https://arxiv.org/abs/2508.09123)
- Badertdinov et al. *SWE-rebench*（p.31–32）. [arXiv:2505.20411](https://arxiv.org/abs/2505.20411)
- Xu et al. *AgentTrek: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials*（p.33–35）. ICLR 2025
- Lu et al. *VideoAgentTrek: Computer Use Pretraining from Unlabeled Videos*（p.36–37）. arXiv 2025
- Ou et al. *Synatra: Turning Indirect Knowledge into Direct Demonstrations for Digital Agents at Scale*（p.40–42）. NeurIPS 2024
- Sun et al. *OS-Genesis: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis*（p.43–44）. ACL 2025
- Murty et al. *NNetNav: Unsupervised Learning of Browser Agents Through Environment Interaction in the Wild*（p.45）. arXiv 2024
- Yang et al. *SWE-smith: Scaling Data for Software Engineering Agents*（p.48–49）. NeurIPS 2025
- Jain et al. *R2E-Gym: Procedural Environments and Hybrid Verifiers for Scaling Open-Weights SWE Agents*（p.50）. COLM 2025
- Fang et al. *Towards General Agentic Intelligence via Environment Scaling*（AgentScaler，p.51）. arXiv 2025
- Yao et al. *τ-bench*（p.54）. ICLR 2025
- Prabhakar et al. *APIGen-MT*（p.55–56）. NeurIPS 2025
- Chen et al. *Scaling Agent Learning via Experience Synthesis*（DreamGym，p.57）. ICLR 2026
- Liang et al. *The SWE-Bench Illusion*（p.66）. 2025
- OpenAI. *Why we no longer evaluate SWE-bench Verified*（p.67）. [文章](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)
- Wen et al. *Language Models Learn to Mislead Humans via RLHF*（p.68 图的实际出处）. [arXiv:2409.12822](https://arxiv.org/abs/2409.12822)
- Wei et al. *SWE-RL*（p.72）. NeurIPS 2025

**课程资源**

- [官方日程](https://cs329z.stanford.edu/#schedule) · [课件 PDF](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf) · [视频](https://youtu.be/HbgZFwWj4vY)

## 与项目的联系

- **对应作业**：官方日程显示 HW2 在这前后发布。
- **对应课程项目**：如果项目需要训练数据或评测任务，先确定是轨迹还是环境，再从五种来源里选成本合适的一种；自己造任务时，一定要有可验证的检查器。
- **工程检查清单**：
  - 每个任务都要有验证器，并检查它能否被钻空子（`.git`、测试文件、退出码）。
  - 合成或挖掘的数据要在真实环境中重放验证。
  - 记录每条数据的来源和成本。
  - 如果用模拟用户或模拟环境，留一部分真实交互做对照。
  - 训练数据覆盖多种 harness，或者统一格式。
  - 训练中定期在领域外任务上评测，防止 SFT 过拟合或 RL 崩溃。
- **与相邻讲次的接口**：[L09](./lecture-09.md) 的 SFT、RL 与蒸馏；[L10](./lecture-10.md) 的 Terminal-Bench 与验证器设计；数据选择与质量（[L12](./lecture-12.md)）；评测与基准（[L13](./lecture-13.md)）；编程 agent（[L18](./lecture-18.md)）。
