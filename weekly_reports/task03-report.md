# Task03 Report

## Task

- Course: Datawhale `base-llm`
- Task: `Task03`
- Topic: 深入大模型架构

## What I Finished

For this task, I completed:

- one study note on modern LLM architecture
- one reflection note on Llama2, MoE, decoding, and in-context learning

## Links

- Notes: [Task03 Notes](../notes/task03-llm-architecture.md)
- Reflection: [Task03 Reflection](../reflections/task03-reflection.md)

## Short Summary

这次 `Task03` 让我对“大模型架构”有了比之前更完整的理解。我现在开始意识到，现代 LLM 不是简单把 Transformer 做大，而是在多个层面持续演化：在结构层面，`Llama2` 通过 `RMSNorm`、`RoPE`、`SwiGLU`、`GQA` 等设计提升训练稳定性和推理效率；在扩展层面，`MoE` 提供了一种“总参数更大、单次计算更稀疏”的路线；在生成层面，`generate()`、`temperature`、`top-k`、`top-p` 等机制决定了 logits 如何一步步变成文本；在能力层面，`in-context learning`、`CoT`、`ToT` 和推理模型又说明了推理阶段本身也会强烈影响模型表现。

对我来说，这章最大的收获不是背下更多术语，而是把几个原本分散的话题串成了一条线：大模型的能力既来自内部结构设计，也来自推理时的计算方式和提示组织方式。这让我对“现代大模型为什么强”有了比之前更系统的认识。

## Source

- Datawhale base-llm course repo: https://github.com/datawhalechina/base-llm
