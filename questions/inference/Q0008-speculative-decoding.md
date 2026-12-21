# Q0008 · 投机解码（Speculative Decoding）为什么能加速？

**小模型先起草多个候选 token，大模型用一次前向计算并行验证多个位置，一轮就可能确定多个 token，从而减少大模型串行执行的次数。**

以贪心解码为例，小模型猜了 `A B C D`。大模型认可 A、B，但在第三个位置选了 X，于是本轮输出 `A B X`，丢弃 C 和依赖它的 D。普通解码需要大模型串行跑 3 次，这里只需 1 次验证，另加小模型的起草时间。

小批量解码常受显存带宽限制，验证多个位置可以复用同一次读入的模型权重。**候选接受率越高、起草成本越低，越容易加速**。如果经常第一个 token 就猜错，反而可能变慢。

随机采样时，标准投机解码通过按概率接受候选、拒绝后从修正分布采样，保持与大模型直接采样相同的输出分布。

参考 [Fast Inference from Transformers via Speculative Decoding（ICML 2023）](https://proceedings.mlr.press/v202/leviathan23a.html)。
