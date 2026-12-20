# Q0006 · 推理集群如何平滑扩缩容和故障恢复？遇到 GPU OOM 怎么自动降级？

**扩容先预热，缩容先停接新请求，故障先隔离。显存吃紧时先减少新负载，避免 OOM 和重试把其他副本也拖垮。**

- **平滑扩缩容**：排队长度、首 token 延迟（TTFT）持续上升且容量不足时，增加副本。新副本加载模型、预热并通过就绪检查后逐步接流量。低负载持续一段时间再缩容，先停止分配新请求，等在途请求完成或达到宽限期再下线。
- **故障恢复**：摘除异常副本，重建并预热后再接流量。尚未返回内容且可安全重试的请求，可以转到健康副本限次重试。已经流式输出的请求需要按已生成内容续传，无法续传时明确报错，避免从头重放。
- **OOM 自动降级**：监控 KV Cache 占用、抢占次数和 GPU OOM 错误。显存压力持续升高时，先降低并发和每批 token 预算，再分流长请求。仍然过载时，按业务约定切到小模型，或对超额请求返回 429。若 OOM 导致引擎失效，隔离并重建该副本。压力持续回落后逐步恢复并发。

**注意**：KV Cache 满不等于 GPU OOM。前者可能触发抢占和重算。如果模型权重本身就放不下，降低并发也没用，需要换量化模型或增加模型分片。

参考 [Kubernetes 自动扩缩容](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)、[健康探针](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) 和 [vLLM 调优指南](https://docs.vllm.ai/en/latest/configuration/optimization/)。
