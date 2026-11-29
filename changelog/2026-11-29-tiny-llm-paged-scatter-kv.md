# 2026-11-29 tiny-llm paged K/V scatter 融合

- 新增 `paged_scatter_blocks_kv` host/device 变体，把每层新 K/V 两次 paged scatter 合并为一次 kernel launch，并复用块表/位置索引计算；非法块 id 跳过语义不变。
- RTX 4090 decode 形状：separate 0.00566 ms，fused 0.00290 ms（kernel pair 1.947×）；24 层 CUDA Graph replay 孤立 kernel 链 0.05353→0.02722 ms（1.967×）。
- patch 后 ctest 273/273；远程环境无 GGUF，未声称端到端 TPOT 收益。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-paged-scatter-kv.md`。
