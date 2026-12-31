# 你好，我是 Nicholas 👋

我在一台显存只有 **4 GB** 的笔记本上，从零训练了 [**Nik-60M**](https://github.com/Nicholas023/Nik-60M)，一个有 5,949 万个参数的中文语言模型。

我用 **12 亿 token** 完成主预训练，把上下文窗口从 1,024 扩展到 4,096，再分别针对检索、分类和对话做微调。

[![Nik-60M 主预训练：从第 6,000 步到第 24,415 步，验证损失从 3.901 降到 3.488。点击查看训练报告。](nik-60m.svg)](https://github.com/Nicholas023/Nik-60M/blob/main/REPORT.md)

[训练报告](https://github.com/Nicholas023/Nik-60M/blob/main/REPORT.md) · [评测数据](https://github.com/Nicholas023/Nik-60M/tree/main/eval) · [训练代码](https://github.com/Nicholas023/Nik-60M/tree/main/src)

## 单卡训练，显存怎么省？

我做了一个 C++17 / CUDA 单卡训练框架 [**Argo**](https://github.com/Nicholas023/Argo)。它在训练前就算好每个张量的使用时间，让不同时使用的张量复用同一块显存。

用 Nik-120M 配置测试时，4 GiB 的 RTX 3050 Ti Laptop 每批能训练 3 条长度为 8,192 的序列。32 步短测的平均吞吐量约为 **12,226 token/s**。[查看测试配置与结果](https://github.com/Nicholas023/Argo/blob/main/Argo/VALIDATION.md)

## 我给编程 Agent 做的工具

我负责设计架构、拆分任务和验收，编程 Agent 负责写代码。下面这些工具解决了我在协作中遇到的几个问题。

- [**dsh-ops**](https://github.com/T-Auto/dsh-ops) · 我参与维护的 DeepSeek Harness 工具集，让 Agent 读写文件时少用 token。我的 [0.3 内核重构 PR](https://github.com/T-Auto/dsh-ops/pull/1342) 已合并。
- [**Swarm It!**](https://github.com/Nicholas023/swarm-it) · 把任务分给多个 Agent 并行执行，明确每个 Agent 能改哪些文件，避免互相覆盖。
- [**dsh-code-review**](https://github.com/Nicholas023/dsh-code-review) · 用只读工具审查代码改动，分别检查潜在缺陷、敏感信息和无关改动。
- [**pi-live-compact**](https://github.com/Nicholas023/pi-live-compact) · 移植到 pi 的上下文管理扩展。工具输出过长时只给模型看节选，完整原文留在本地，按需读取。

---

> 「用户可能是多模态的」—— DeepSeek
