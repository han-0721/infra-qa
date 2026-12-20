# Q0005 · 跨机 PD 分离时，KV Cache 逐层传还是整块传？怎么降低 TTFT？

**长输入优先考虑按层或按几层一组异步传，短输入可以整块传。能否降低首 token 延迟（TTFT），取决于首 token 返回前是否要等 KV 传输。**

- **逐层或分组传**：Prefill 算完前几层就发送它们的 KV，同时继续算后面的层。这样能隐藏部分传输时间，但切得太细会增加发送和同步开销。
- **整块传**：等 Prefill 全部算完再集中发送。传输次数少，适合 KV 量小、启动开销占比较高的场景。

**怎么降低 TTFT？** 如果 Prefill 端能采样首 token，就通过网关立即流式返回，无需等 Decode 端收齐 KV。此时优先减少排队、复用前缀缓存。KV 交接慢主要会拉长第一、第二个 token 之间的间隔。

如果首 token 必须等 Decode 端接手后才能返回，就提前分配接收缓冲区，使用 RDMA 异步分组传输，尽量让传输和 Prefill 计算重叠。

参考 [DistServe](https://arxiv.org/html/2401.09670v3)、[vLLM 逐层传输接口](https://docs.vllm.ai/en/latest/api/vllm/distributed/kv_transfer/kv_connector/v1/base/) 和 [NVIDIA Dynamo 的 KV 传输优化指南](https://docs.nvidia.com/dynamo/dev/knowledge-base/modular-components/nixl/tune-kv-transfer-performance)。
