# 2026-11-29 tiny-llm Q/K/V bias 融合

- 新增 `kernels::add_bias_qkv_inplace`，在三个 bias 都存在时把 Q/K/V 三次 broadcast bias add 合并为一次 kernel launch；缺失任一 bias 时保留逐张量 fallback。
- RTX 4090：separate Q/K/V bias 0.00855 ms，fused 0.00290 ms（该 kernel group 2.950×）；24 层 CUDA Graph replay 孤立 kernel 链 0.06355→0.02286 ms（2.781×）。
- patch 后 ctest 272/272；远程环境无 GGUF，未声称端到端 TPOT 收益。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-qkv-bias.md`。
