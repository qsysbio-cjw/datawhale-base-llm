# AI4Science Ecosystem Overview

## 1. 为什么 AI4Science 值得单独看

`AI4Science`（AI for Science）不是一个单一技术点，而是一个交叉生态。

它至少同时涉及：

- AI / ML / LLM / foundation models
- scientific data
- domain knowledge
- simulation
- experimental validation
- workflow integration

所以它天然容易出现“上下游彼此不理解”的问题。

## 2. 一个更实用的分层

我目前更愿意把 AI4Science 分成四层：

### 2.1 上游：基础模型和通用能力

这一层更偏 CS / AI / ML。

典型工作包括：

- foundation models
- reasoning models
- scientific LLMs
- multimodal models
- agents
- tool use
- infrastructure and compute

这一层最常见的评价标准是：

- benchmark
- generalization
- scaling
- novelty

### 2.2 中游：scientific adaptation / workflow integration

这一层通常最容易被低估，但往往最关键。

它做的事情包括：

- 把通用模型接到具体 scientific domain
- 设计数据流、评测方式和 benchmark
- 连接文献、数据库、实验数据、内部知识和工具
- 把模型能力嵌入真实科研流程

这是很多人说的“adapter”层。

### 2.3 下游：具体科学问题

这一层更贴近具体应用问题，例如：

- drug discovery
- protein engineering
- genomics
- materials discovery
- climate / weather
- scientific writing and literature synthesis

### 2.4 转化层：从模型输出到现实价值

这一层关注：

- wet-lab validation
- reproducibility
- deployment
- regulatory constraints
- business or clinical value

这也是很多“看起来很强的模型”真正容易掉链子的地方。

## 3. 为什么会出现“鄙视链”

我目前的判断是，这不是简单的人际问题，而是**评价体系不一致**。

### 3.1 上游更看重什么

- model novelty
- benchmark score
- reasoning ability
- scaling behavior
- publication impact

### 3.2 中游更看重什么

- problem framing
- domain fit
- data quality
- workflow robustness
- tool and system integration

### 3.3 下游更看重什么

- experimental validation
- reproducibility
- scientific usefulness
- cost, speed, and decision quality

于是就会形成一种常见冲突：

- 上游觉得中游“只是接管线、调包、没创新”
- 中游觉得上游“只会刷 benchmark，不懂真实科学约束”
- 下游觉得前两者“离真实发现和实验太远”

## 4. 2026 年这个问题有缓解吗

有缓解，但没有消失。

从最近公开材料看，AI4Science 的热度在快速上升，但“从模型能力到真实科学发现”的链条依然没有完全打通。

### 4.1 一个重要信号：Stanford HAI AI Index 2026

Stanford HAI 在 `2026 AI Index` 里新增了 science 章节，这本身就说明 AI 在科学领域已经成为一个重要主题。

几个关键信号：

- AI-related scientific publications continue to grow quickly
- frontier models in science are getting stronger
- but on end-to-end scientific research tasks, the best AI agents are still clearly below PhD experts
- experimentally confirmed AI discoveries remain relatively limited

这说明：

> 模型能力在上升，但真实科研流程中的闭环验证仍然是瓶颈。

## 5. OpenAI 在 biology / drug discovery 方向的新动作

### 5.1 GPT-Rosalind

根据 OpenAI 在 **2026-04-16** 发布的官方文章，OpenAI 推出了 `GPT-Rosalind`，定位是：

> a purpose-built model to accelerate scientific research and drug discovery

它面向的领域包括：

- biology
- drug discovery
- translational medicine

官方表述中提到的重点能力包括：

- reasoning over molecules, proteins, genes, pathways, and disease biology
- scientific tool use
- literature review
- sequence-to-function interpretation
- experimental planning
- data analysis

这说明 OpenAI 已经不只是泛泛地讲“AI 可以帮助科学”，而是在正式推出一个**面向 life sciences research 的专门模型系列**。

### 5.2 它更像什么，不像什么

我当前的理解是，`GPT-Rosalind` 更像：

- life-science-oriented reasoning model
- scientific workflow model
- early discovery copilot

而不太像：

- 一个直接替代 wet lab 的系统
- 一个独立完成药物发现闭环的自动科学家

从官方描述看，它当前最适合的阶段主要还是：

- target biology
- mechanism understanding
- literature synthesis
- omics interpretation
- early discovery workflows

也就是说，它更偏“提高早期 discovery workflow 的效率和决策质量”，而不是直接完成最后的实验确认。

### 5.3 配套生态

OpenAI 还提到：

- 推出 Life Sciences research plugin for Codex
- 连接 50+ scientific tools and data sources
- 与 Amgen, Moderna, Thermo Fisher, Allen Institute 等合作

这其实也再次说明：

> AI4Science 不是只有模型本身，工具连接和 workflow integration 同样重要。

## 6. 从 biotech 背景来看，这意味着什么

如果我是 biotech 背景来看这个领域，我会特别注意一件事：

真正有价值的位置，不一定是最 flashy 的 foundation model 层。

相反，下面这些角色可能更有现实杠杆：

- scientific translator
- workflow integrator
- problem framer
- evaluation designer
- validation bridge

也就是能把：

- domain problem
- model capability
- experimental constraint

真正接起来的人。

## 7. 我当前的判断

### 7.1 关于产业连接

我当前认同这样一个判断：

> AI4Science 的核心矛盾不是“模型够不够强”，而是“模型能力、科研工作流、验证体系和跨层协作之间还没有被很好连接起来”。

### 7.2 关于“中游 adapter”层

我不认为这一层是低价值层，反而它很可能是最被低估的一层。

原因很简单：

- 真实科研问题不是干净 benchmark
- 数据标准经常不统一
- 实验成本高
- 反馈慢
- 结果必须可验证

这些都要求有人把“模型能力”翻译成“科学工作流能力”。

### 7.3 关于 OpenAI 这次动作

`GPT-Rosalind` 的出现说明一个趋势：

> 通用大模型公司正在开始更认真地进入 domain-specific scientific modeling，而不是只停留在“ChatGPT 可以辅助科研”这种泛泛表述。

但这并不等于 AI4Science 的链条已经打通。
更准确地说，它意味着：

- 上游能力在继续增强
- 中游和转化层的重要性反而更高

## 8. 我会怎么记这件事

一句压缩版总结：

> AI4Science 不是单个模型问题，而是一个“基础模型 + scientific workflow + domain knowledge + validation”共同组成的系统工程。2026 年它比前几年更热，但真正把上下游打通，仍然是核心难题。

## 9. Sources

- OpenAI, *Introducing GPT-Rosalind for life sciences research* (2026-04-16): https://openai.com/index/introducing-gpt-rosalind/
- OpenAI Help Center, *Introducing GPT-Rosalind for life sciences research*: https://help.openai.com/en/articles/20001193-introducing-gpt-rosalind-for-life-sciences-research
- OpenAI, *Preparing for future AI capabilities in biology* (2025-06-18): https://openai.com/index/preparing-for-future-ai-capabilities-in-biology/
- Stanford HAI, *2026 AI Index Report - Science*: https://hai.stanford.edu/ai-index/2026-ai-index-report/science
- TIME, *AI Is Getting Better at Science. OpenAI Is Testing How Far It Can Go* (2025-12-16): https://time.com/7341081/openai-frontierscience-benchmark/
- Nature, *AI for Science 2025*: https://www.nature.com/articles/d42473-025-00161-3
