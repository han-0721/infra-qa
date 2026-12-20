# Q0002 · FlashAttention 主要省了什么？在 Decode 阶段一定能明显加速吗？

**FlashAttention 主要节省显存（HBM）读写和中间结果占用的空间。Decode 阶段不一定有明显加速。**

- **Prefill**：输入长度为 N 时，每个注意力头的分数矩阵大小为 `N × N`。FlashAttention 通过分块计算和在线 Softmax，边算边累积输出，避免把完整的分数矩阵和概率矩阵写回显存再读出。标准稠密注意力的计算量仍是平方级。
- **Decode**：常规单 token 解码时，每个头只有一个 Query，分数矩阵变成 `1 × N`，能省掉的中间读写少得多。此时仍要读取历史 KV Cache，小批量下 GPU 并行度也可能不足。

长上下文、小批量时，Flash-Decoding 可以沿 KV 序列维度分块并行，让更多 GPU 核心参与计算。

参考 [FlashAttention 原论文](https://arxiv.org/abs/2205.14135) 和 [Flash-Decoding 技术说明](https://pytorch.org/blog/flash-decoding/)。
