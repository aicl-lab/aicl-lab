# 2026-11-29 tiny-llm decode 小 kernel 组合链测量

- 24 层 CUDA Graph 孤立链：separate 216 nodes 0.23569 ms，fused 96 nodes 0.12884 ms（1.829×，约 4.452 µs/layer）。
- 该口径省略共同 GEMM/attention，只证明 kernel 边界减少，不代表端到端 TPOT。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-composite-small-kernels.md`。
