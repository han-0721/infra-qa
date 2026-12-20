# Q0007 · Continuous Batching 和离线固定组批有什么区别？

**固定组批要等整批结束才能补入新请求，Continuous Batching（连续批处理）每轮生成都可以调整批次。**

假设最多同时处理两个请求，A 生成 10 个 token，B 生成 100 个，C 正在排队。

- **固定组批**：A 在第 10 轮结束，C 仍要等 B 跑完第 100 轮才能加入。
- **连续批处理**：A 结束后，只要显存和 token 预算允许，下一轮就能安排 C 做 Prefill，同时 B 继续生成。

请求长短差异大、队列里又有任务时，连续批处理能减少空等，通常可以提高吞吐量、缩短排队时间。

**离线也能用连续批处理。** 离线描述的是请求可以预先收集好，连续批处理描述的是推理引擎如何调度这些请求。

参考 [Orca（OSDI 2022）](https://www.usenix.org/conference/osdi22/presentation/yu) 和 [Transformers 连续批处理文档](https://huggingface.co/docs/transformers/en/continuous_batching)。
