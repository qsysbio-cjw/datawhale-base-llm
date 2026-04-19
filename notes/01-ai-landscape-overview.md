# AI Landscape Overview

## 1. 为什么要先看 AI 全景

如果一开始只盯着 `NLP`、`LLM`、`Transformer`，很容易产生一种错觉，好像它们就是整个 AI。

其实不是。

更准确地说：

- `Artificial Intelligence` 是一个大领域
- `NLP` 是其中一个重要子领域
- `LLM` 是 NLP 发展到当前阶段的一种核心模型范式

所以在进入更具体的模型之前，先把 AI 全景拆开，会更容易建立系统感。

## 2. 一个粗粒度的层级关系

如果画一个非常粗的结构，大概可以这样理解：

```text
Computer Science
└── Artificial Intelligence
    ├── Machine Learning
    │   ├── Classical ML
    │   └── Deep Learning
    ├── Natural Language Processing
    ├── Computer Vision
    ├── Speech and Audio
    ├── Reinforcement Learning
    ├── Robotics / Embodied AI
    ├── Knowledge Representation and Reasoning
    ├── Search / Planning
    └── Multi-modal AI
```

这里要注意：

- `Machine Learning` 更像方法层
- `NLP / CV / Speech / Robotics` 更像任务或应用领域
- 它们之间不是完全并列，也不是完全包含关系

## 3. Artificial Intelligence 可以怎么拆

为了更系统地理解，我会把 AI 拆成三种维度：

1. 按“研究对象”拆
2. 按“任务目标”拆
3. 按“方法工具”拆

这样看会比只按热门名词分类更清楚。

## 4. 按研究对象拆

### 4.1 Language

研究对象是自然语言，也就是文本、语言结构、语言意义和语言生成。

对应领域：

- `NLP`
- `LLM`
- dialogue systems
- machine translation

### 4.2 Vision

研究对象是图像和视频。

对应领域：

- `Computer Vision`
- image classification
- object detection
- segmentation
- video understanding

### 4.3 Speech / Audio

研究对象是语音和音频信号。

对应领域：

- automatic speech recognition
- text-to-speech
- speaker recognition
- audio event detection

### 4.4 Action / Control

研究对象是动作、决策、控制和环境反馈。

对应领域：

- `Reinforcement Learning`
- `Robotics`
- `Embodied AI`
- control systems

### 4.5 Structured Knowledge

研究对象是规则、逻辑、图结构知识和显式符号表示。

对应领域：

- knowledge graph
- symbolic AI
- logic reasoning
- expert systems

## 5. 按任务目标拆

### 5.1 Understanding

目标是“看懂”输入。

例如：

- 文本分类
- 情感分析
- 命名实体识别
- 图像分类
- 目标检测

### 5.2 Generation

目标是“生成”输出。

例如：

- 文本生成
- 机器翻译
- 摘要生成
- 图像生成
- 语音合成

### 5.3 Retrieval

目标是“从大量信息中找到相关内容”。

例如：

- 搜索引擎
- 向量检索
- RAG 系统

### 5.4 Prediction

目标是“预测未来结果或标签”。

例如：

- 价格预测
- 风险预测
- 用户行为预测

### 5.5 Decision-making

目标是“在多个可能动作里做选择”。

例如：

- 强化学习中的策略学习
- 智能体规划
- 游戏 AI

### 5.6 Control

目标是“让系统稳定执行动作”。

例如：

- PID 控制
- 机器人控制
- 自动驾驶中的低层控制

## 6. 按方法工具拆

### 6.1 Rule-based methods

早期 AI 很多系统依赖人工规则。

特点：

- 可解释
- 可控
- 但难扩展，脆弱

### 6.2 Classical Machine Learning

依赖手工特征 + 统计学习方法。

例如：

- logistic regression
- SVM
- decision tree
- CRF
- HMM

### 6.3 Deep Learning

通过神经网络自动学习表示。

例如：

- CNN
- RNN
- LSTM
- Transformer

### 6.4 Large Models

在深度学习基础上，进一步依赖大规模参数、大规模数据和预训练。

例如：

- BERT
- GPT
- multi-modal foundation models

## 7. NLP 在 AI 里的位置

`NLP` 的核心目标是让机器处理人类语言。

它通常包括两大块：

- `NLU`：Natural Language Understanding
- `NLG`：Natural Language Generation

你可以简单理解为：

- `NLU` 偏“读懂”
- `NLG` 偏“说出”

NLP 不是整个 AI，但它和很多方向都连接得非常紧：

- 和 `Speech` 连接，形成语音助手
- 和 `Search` 连接，形成语义检索、RAG
- 和 `CV` 连接，形成多模态模型
- 和 `Robotics` 连接，形成语言控制机器人

## 8. NLP 和相关领域的区别

### 8.1 NLP vs Computer Vision

- `NLP` 处理语言
- `CV` 处理图像和视频

差异的本质在于：

- NLP 处理的是离散 token 序列
- CV 处理的是连续视觉信号

### 8.2 NLP vs Speech

- `Speech` 更关注声音信号本身
- `NLP` 更关注语言内容和语言结构

可以粗略理解成：

- Speech 负责“听到”
- NLP 负责“听懂”

### 8.3 NLP vs Retrieval / Search

- `NLP` 更偏语言理解和生成
- `IR / Search` 更偏从大量信息中找到相关结果

但现在两者已经越来越融合。

### 8.4 NLP vs Knowledge Graph

- `NLP` 从文本中抽取和表达信息
- `Knowledge Graph` 更强调把知识组织成结构化图谱

### 8.5 NLP vs Robotics / Embodied AI

- `NLP` 核心是语言
- `Robotics / Embodied AI` 核心是感知、决策、控制、行动

但语言现在经常成为机器人高层指令接口，所以两者联系越来越强。

## 9. LLM 在 AI 里的位置

`LLM` 不是整个 AI，也不是整个 NLP。

更合适的理解是：

> LLM 是 NLP 发展到当前阶段的一种核心模型范式，并且正在向多模态、检索、智能体、具身智能等方向扩展。

所以：

- 以前没有 LLM，NLP 也存在
- NLP 的历史里还有规则系统、统计模型、RNN、BERT 等很多阶段
- 现在学 `base-llm`，本质上是在学 NLP 如何一步步发展到现代 LLM

## 10. 为什么现在会觉得很多方向都和 NLP 有关

这是一个正常感觉，因为语言天然是人机交互的中枢。

现在很多系统都会把语言作为统一接口：

- 搜索系统用语言提问
- 多模态模型用文字描述图像
- 代码模型用自然语言生成代码
- 机器人系统用语言接收高层任务

所以你会觉得 NLP “到处都在”，但这不等于 NLP 覆盖了一切，而是因为语言成了一个通用桥梁。

## 11. 对我当前学习最重要的结论

对我现在这个阶段，最重要的不是背很多领域名字，而是先建立下面这个框架：

1. AI 是大领域
2. NLP 是其中一个关键子领域
3. LLM 是 NLP 的当前热点范式
4. NLP 和 CV、Speech、Search、Robotics 都有关联，但不等于它们

这样后面再看 `Transformer`、`BERT`、`GPT`、`RAG`、`VLA` 这些词时，就更不容易混淆。

## 12. 当前我会怎么记

如果压缩成一句最简版本，我会这样记：

> AI 是总领域，ML/DL 是方法，NLP/CV/Speech/Robotics 是处理不同对象的方向，LLM 是 NLP 演进到当前阶段的重要模型形态。
