# 2026-11-29 tiny-llm FP16 small-M LM head

- 同步 tiny-llm FP16 transposed small-M 行融合：M∈{2,4,8} 时 LM head 权重读取摊薄到 batch 行，bitwise 对齐；RTX 4090 ctest 280/280。
- kernel-only 证据：M=8,K=896，N=32768 为 3.317×，N=65536 为 8.679×；不外推真实模型端到端 TPOT。
