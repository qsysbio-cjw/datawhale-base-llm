# Task01 Report

## Task

- Course: Datawhale `base-llm`
- Task: `Task01`
- Topic: Attention mechanism and Transformer

## What I Finished

For this task, I completed:

- one set of study notes on attention and Transformer
- one reflection note on what I currently understand and what still feels unclear

## Links

- Notes: [Task01 Notes](../notes/task01-attention-transformer.md)
- Reflection: [Task01 Reflection](../reflections/task01-reflection.md)

## Short Summary

这次 `Task01` 对我来说最大的收获，不是完全吃透了所有公式，而是先建立了一个比较清晰的直觉框架。我现在能理解 `seq2seq` 是什么，也能理解 `attention` 为什么重要：模型在处理当前 token 时，并不是平均看待所有上下文，而是会动态地关注更相关的信息。

我还初步理解了为什么 `Transformer` 会成为现代 LLM 的基础结构。它不是单纯“效果好”，而是因为它把 attention 机制放在了核心位置，让模型更容易处理长距离依赖，同时也更适合并行训练。这次学习之后，我也开始能区分 `cross-attention`、`self-attention` 和 `masked self-attention` 这些概念了，而不是把它们都笼统地理解成“注意力”。

不过我也意识到，自己现在的理解还主要停留在 intuition level。像 `QKV` 的矩阵运算、scaling、masking，以及原始 Transformer 和 GPT 这类模型之间的联系，我都还需要继续补。对我来说，这次任务更像是建立了一个 entry point，后面还需要继续反复看和整理。

## Source

- Datawhale base-llm course repo: https://github.com/datawhalechina/base-llm
