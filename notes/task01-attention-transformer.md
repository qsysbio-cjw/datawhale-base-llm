# Task01 Notes: Attention and Transformer

## Course Info

- Course: Datawhale `base-llm`
- Task: `Task01`
- Topic: Attention mechanism and Transformer
- Reference:
  - https://github.com/datawhalechina/base-llm

## 1. 目前我对 seq2seq 的理解

一开始我看到 `Sequence to Sequence` 的时候有点懵，但后来发现它的意思其实很朴素：

- 输入是一个序列
- 输出也是一个序列

比如：

- 英文翻译成中文
- 一段文本生成摘要
- 输入一句话，输出一句回答

所以 `seq2seq` 先不要把它想得太复杂，它本质上是在做“一个序列到另一个序列”的映射。

## 2. 为什么会需要 Attention

我目前的理解是，早期模型在处理句子时，虽然也能按顺序读进去，但如果句子很长，前面的信息可能会慢慢丢失。

这时候就会出现一个问题：

> 当模型正在处理当前这个词时，它到底应该重点看前面哪些词？

`Attention` 就是在解决这个问题。

可以把它理解成：

- 不是所有词都同样重要
- 模型应该动态决定“现在重点关注谁”
- 这种“关注程度”可以用不同权重表示

教材里这里还有一个很关键的词，叫 `information bottleneck`，也就是“信息瓶颈”。

我目前的理解是：

- 早期 `Seq2Seq` 想把整个输入序列压缩成一个固定长度的向量
- 这种做法在句子变长之后，容易丢失细节
- 所以 Attention 的出现，本质上是在缓解这种信息瓶颈

## 3. 我对 Attention 的直觉理解

如果不用公式，我现在更愿意把 attention 理解成一种“加权汇总信息”的方法。

大概过程是：

1. 看当前 token 和其他 token 的关系
2. 判断谁更相关
3. 给相关的部分更高权重
4. 把这些信息汇总起来

所以 attention 的重点不是“看全部”，而是“有选择地看”。

## 4. Q, K, V 的初步理解

教程里经常会看到：

- `Query`
- `Key`
- `Value`

我现在的理解还是偏直觉版：

- `Query`：我现在想找什么
- `Key`：我这里能不能和你的需求匹配上
- `Value`：如果匹配上了，我真正提供什么信息

虽然这个理解还不够数学化，但它对入门很有帮助。

至少它让我知道，attention 不是随便把词混起来，而是分成：

- 先匹配
- 再分配权重
- 最后取信息

## 5. 什么是 Self-Attention

`Self-Attention` 可以理解成：一句话里的每个词，都可以去看这句话里的其他词。

也就是说，一个词在形成表示的时候，不只是看自己，还会参考上下文里别的词。

我觉得这点很重要，因为语言理解往往依赖上下文。

比如一句话里，一个代词到底指谁，可能要看前面很远的词。
如果只能机械地一步一步传递信息，就容易不够灵活。

这次我对着教材读的时候，还新分清了一个以前比较模糊的点：

- 在 `Seq2Seq + Attention` 里，更接近的是 `cross-attention`
- 在 `Transformer` 里，核心讲的是 `self-attention`

我现在对它们的直觉区分是：

- `cross-attention`：一个序列去看另一个序列
- `self-attention`：一个序列看它自己内部的所有位置

这让我更能理解 Attention 是怎么一步步发展到 Transformer 的。

## 6. 为什么 Transformer 很重要

我目前最粗略但也最实用的理解是：

`Transformer` 是一种以 attention 为核心的模型结构。

它的重要性主要体现在两点：

1. 它比很多早期循环模型更容易并行计算
2. 它更擅长处理长距离依赖

以前我只是知道“LLM 和 Transformer 有关”，现在我开始明白，关键不是它名字厉害，而是它改变了信息处理方式。

## 7. Multi-Head Attention 的理解

`Multi-Head Attention` 我现在把它理解成“从多个角度同时看句子”。

一个 head 可能更关注某一类关系，另一个 head 可能关注另一类关系。

虽然我现在还不能非常精确地说每个 head 学到了什么，但我能理解：

- 只看一种关系不够
- 语言里同时有语法、语义、位置等不同层面的关系
- 所以多头机制会更强

## 8. Positional Encoding 为什么需要

这里我一开始也有点困惑。

后来我理解成：

- embedding 告诉模型“这是什么词”
- positional encoding 告诉模型“这个词在第几个位置”

因为 Transformer 本身不像 RNN 那样天然按顺序一步步传，所以它必须额外知道位置信息。

否则模型可能知道词有哪些，但不一定清楚它们的顺序关系。

## 9. Decoder 为什么要 Mask

这是我看教材后觉得很值得补上的一点。

在 `decoder` 里，并不是普通的 self-attention，而是 `masked self-attention`。

原因很直接：

- decoder 是一个词一个词往后生成的
- 当它预测当前词时，不能提前偷看未来的词

所以要用 `mask` 把未来位置挡住。

我会把它理解成一种很重要的约束：

> 模型只能根据已经出现的内容来预测下一个词，而不能直接看到后面的答案。

## 10. 我目前的阶段性总结

到目前为止，我能抓住的重点是：

- `seq2seq` 是序列到序列的任务形式
- 早期 `Seq2Seq` 的一个问题是 `information bottleneck`
- `attention` 的核心是动态关注更相关的信息
- `cross-attention` 和 `self-attention` 不是一回事
- `self-attention` 让一个序列内部的 token 可以直接互相作用
- `Transformer` 把 attention 变成核心结构
- decoder 里通常还需要 `masked self-attention`
- positional encoding 是为了补上位置信息

## 11. 目前还没完全搞懂的地方

我现在还有几个点没有彻底吃透：

- attention 的矩阵计算过程
- 为什么公式里要除以 `sqrt(d_k)`
- masking 在语言模型里具体怎么起作用
- 原始 Transformer 和 GPT 这类 decoder-only 模型到底是什么关系

不过这也让我意识到，概念理解和公式理解不是一回事。
目前先把直觉建立起来，对我这个阶段更重要。

## 12. References

- Datawhale base-llm course: https://github.com/datawhalechina/base-llm
- Additional references can be added later when I revise this note
