# 2026-11-29 trifuse SGEMM BLOCK_K 默认审计

- 在 RTX 4090 上扫描 `sgemm` tile 后，仅采纳最小稳健修改：fp16/bf16 默认 `BLOCK_K=64`，fp32 保留 32。
- K 较大 shape 提升约 2–8%，`(512,11264,4096)` 约 133.3 → 143.5 TFLOPS；完整 pytest 133/133 通过。
- 更激进的 `BLOCK_M/N` 组合无跨 shape 一致优势，已作为被否方案记录在 trifuse 决策笔记与证据包中。
