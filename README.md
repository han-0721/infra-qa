# AI Infra 面试问答

按考点整理面试问题，方便面试前快速复习。每题先用一句话回答，再解释关键原理。涉及性能取舍时，说明结论在什么条件下成立。

## 分类索引

| 分类 | 主要考点 | 题数 |
| --- | --- | ---: |
| 计算机基础与系统编程 | Linux、进程与线程、内存管理、C++、Python | 0 |
| GPU 与 CUDA | GPU 架构、存储层次、线程调度、访存优化 | 0 |
| [模型与框架基础](#模型与框架基础) | Transformer、Attention、PyTorch、自动微分 | 1 |
| [分布式通信](#分布式通信) | 集合通信、NCCL、RDMA、网络拓扑 | 1 |
| [训练系统](#训练系统) | 数据并行、张量并行、流水线并行、专家并行、ZeRO、FSDP | 1 |
| [推理与服务](#推理与服务) | Prefill、Decode、KV Cache、量化、请求调度、投机解码 | 5 |
| [算子与编译优化](#算子与编译优化) | FlashAttention、算子融合、Triton、计算图、编译器优化 | 1 |
| [集群与性能排查](#集群与性能排查) | 扩缩容、故障恢复、OOM 降级、性能分析 | 1 |

## 题目目录

### 模型与框架基础

- [Q0009 · GQA 和 MHA 有什么区别？](questions/models-frameworks/Q0009-gqa-vs-mha.md)

### 分布式通信

- [Q0004 · 怎么粗估 NCCL 通信瓶颈？PCIe、NVSwitch、RDMA 分别适合什么拓扑？](questions/communication/Q0004-nccl-bandwidth-topology.md)

### 训练系统

- [Q0003 · 张量并行、流水线并行、专家并行各自解决什么问题？跨机带宽紧张时怎么取舍？](questions/training/Q0003-tp-pp-ep.md)

### 推理与服务

- [Q0001 · 为什么在长文本场景下，分开调度 Prefill 和 Decode 通常效果更好？](questions/inference/Q0001-prefill-decode-scheduling.md)
- [Q0005 · 跨机 PD 分离时，KV Cache 逐层传还是整块传？怎么降低 TTFT？](questions/inference/Q0005-pd-kv-transfer-ttft.md)
- [Q0007 · Continuous Batching 和离线固定组批有什么区别？](questions/inference/Q0007-continuous-vs-static-batching.md)
- [Q0008 · 投机解码（Speculative Decoding）为什么能加速？](questions/inference/Q0008-speculative-decoding.md)
- [Q0010 · KV Cache 量化到 INT8 有哪些收益和风险？](questions/inference/Q0010-int8-kv-cache.md)

### 算子与编译优化

- [Q0002 · FlashAttention 主要省了什么？在 Decode 阶段一定能明显加速吗？](questions/kernels-compilers/Q0002-flashattention-decode.md)

### 集群与性能排查

- [Q0006 · 推理集群如何平滑扩缩容和故障恢复？遇到 GPU OOM 怎么自动降级？](questions/cluster-performance/Q0006-inference-scaling-recovery-oom.md)
