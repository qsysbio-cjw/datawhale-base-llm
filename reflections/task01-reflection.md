# Task01 Reflection: Attention and Transformer

## Learning Reflection

今天学习 `Attention` 和 `Transformer` 的时候，我最大的感受是，这部分内容确实比我原来想象得难，尤其我是 biotech 背景，对 NLP 和深度学习的很多术语并不熟。刚开始看到 `Sequence to Sequence`、`self-attention`、`QKV` 这些词的时候，会有一种信息量很大的感觉，不太容易一下子抓住重点。

不过看了一遍之后，我觉得自己并不是完全没懂，而是开始有了一个初步的框架。比如我现在能理解，`seq2seq` 说白了就是“输入一个序列，输出另一个序列”；而 `attention` 的核心思想，是让模型在处理当前内容时，动态决定应该更关注哪些位置的信息。

我目前印象最深的一点是，Transformer 的强大不是一句“它很厉害”就能解释的，而是因为它把 attention 变成了核心机制。这种方法相比以前那种一步一步传递信息的模型，似乎更适合处理长距离依赖，也更适合并行训练。虽然我现在还不能把所有公式讲清楚，但至少已经开始知道它为什么重要了。

当然，我也很清楚自己现在的理解还是偏直觉层面的。比如 `Q`、`K`、`V` 的矩阵计算过程、为什么要做 scaling、masking 到底怎么影响结果，这些地方我都还没有完全吃透。所以我觉得这次任务对我来说最大的价值，不是“已经学会了”，而是先把一个原本很抽象的主题变得没那么陌生。

接下来我希望自己能继续把这部分内容拆小一点学，先稳住概念，再慢慢去理解公式和代码实现。对我这种跨背景学习者来说，先建立 intuition，再补 formal details，可能是更合适的路径。

## Source

- Datawhale base-llm course: https://github.com/datawhalechina/base-llm
