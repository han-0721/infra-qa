# Q0001 · 为什么在长文本场景下，分开调度 Prefill 和 Decode 通常效果更好？

**输入越长，Prefill 耗时越久，越容易拖慢其他请求的 Decode。分开调度可以减少这种干扰，让流式输出更平稳。**

比如请求 A 正在逐个生成 token，这时请求 B 发来一篇长文。如果把 B 的整段 Prefill 和 A 的一步 Decode 放在同一批次，A 就得等这一大批算完才能生成下一个 token。分开调度后，可以给 Decode 预留资源，让 A 按时继续生成，减少相邻 token 之间的长停顿。

如果两个阶段部署在不同 GPU 上，还要传输 KV Cache。输入越长，传输量越大，带宽不足时可能抵消收益。

参考 [DistServe（OSDI 2024）](https://arxiv.org/abs/2401.09670)。
