# Q0009 · GQA 和 MHA 有什么区别？

**MHA 中每个 Query 头独享一组 K、V。GQA 把 Query 头分组，组内共享 K、V，但每个 Query 头仍独立计算注意力权重。**

以 32 个 Query 头为例：

| 注意力机制 | KV 头数 | 每个 KV 头服务的 Query 头数 |
| --- | ---: | ---: |
| MHA（多头注意力） | 32 | 1 |
| GQA（分组查询注意力） | 8 | 4 |

在层数、序列长度、批大小、头维度和存储精度相同的情况下，KV Cache 大小与 KV 头数成正比。这个例子中，GQA 的 KV Cache 只有 MHA 的 **8/32 = 1/4**，节省 **75%**。

Decode 时，组内复用 K、V 可以减少显存读取。由于 32 个 Query 头仍要各自计算注意力，缓存缩小到 1/4 并不意味着推理速度提升到 4 倍。

参考 [GQA 原论文（EMNLP 2023）](https://aclanthology.org/2023.emnlp-main.298/)。
