# Q0010 · KV Cache 量化到 INT8 有哪些收益和风险？

**从 FP16/BF16 换成 INT8，K、V 数据本身的显存占用减半。主要风险是量化误差影响回答质量，以及量化、反量化开销抵消加速收益。**

- **收益**：每个元素从 2 字节降到 1 字节。原本 8 GiB 的 K、V 数据变为 4 GiB，另需少量空间存缩放因子。模型权重大小不变。节省出的显存可支持更长上下文或更高并发。长上下文 Decode 如果受 KV 读取带宽限制，也可能更快。
- **精度风险**：缩放因子不合适时，异常值可能被截断，或让普通数值的舍入误差变大。K 的误差会改变注意力权重，V 的误差会影响加权求和的结果。
- **性能风险**：写入时要量化，读取时通常要反量化。短上下文下，或反量化没有融合进注意力算子时，延迟可能反而上升。

上线前用相同请求和并发，对比量化前后的长文本检索准确率、显存占用、吞吐量和每个输出 token 的耗时（TPOT）。

参考 [TensorRT-LLM 的 INT8 KV Cache 实现](https://nvidia.github.io/TensorRT-LLM/features/attention.html) 和 [Transformers 缓存策略](https://huggingface.co/docs/transformers/kv_cache)。
