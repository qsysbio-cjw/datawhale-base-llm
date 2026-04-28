# Task04 Report

## Task

- Course: Datawhale `base-llm`
- Task: `Task04`
- Topic: 参数高效微调

## What I Finished

For this task, I completed:

- one study note on PEFT, LoRA, AdaLoRA, and QLoRA
- one reflection note on why parameter-efficient fine-tuning became the practical mainstream

## Links

- Notes: [Task04 Notes](../notes/task04-peft-and-lora.md)
- Reflection: [Task04 Reflection](../reflections/task04-reflection.md)

## Short Summary

这次 `Task04` 让我对“大模型微调为什么不能再默认全量微调”有了更清楚的理解。随着模型参数规模越来越大，全量微调在显存、训练成本、存储和稳定性上的代价都变得很高，因此 `PEFT` 才成为更现实的选择。它的核心思想是冻结大部分预训练参数，只训练极小一部分可学习参数，或者附加一些轻量级模块来完成任务适配。

在具体方法里，我现在最关注的是 `LoRA`。因为它不像 Adapter 那样引入明显推理延迟，也不像纯 Prompt 路线那样过度依赖模型规模，而是通过低秩分解去近似权重更新，在效果、显存、参数量和工程可用性之间取得了很好的平衡。再往后发展的 `AdaLoRA` 和 `QLoRA`，则分别体现了“更智能地分配参数预算”和“进一步压低显存成本”这两条自然延伸路线。

## Source

- Datawhale base-llm course repo: https://github.com/datawhalechina/base-llm
