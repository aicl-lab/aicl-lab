# 2026-11-29 tiny-llm batch paged scatter 融合

- batch decode 在 FFI 连续 block-table 布局下把逐行 K/V scatter 合并为一次 batched kernel；非连续布局保留逐行 fallback。
- RTX 4090 B=8、24 层 CUDA Graph 孤立 scatter 链 0.214391→0.029143 ms（7.357×）；串行 ctest 276/276。该结果仍只代表 kernel boundary，不能外推端到端 TPOT。
- portfolio evidence index 已同步。
