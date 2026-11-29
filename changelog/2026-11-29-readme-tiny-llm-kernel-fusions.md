# 2026-11-29 README tiny-llm 门禁与融合证据刷新

- 项目卡片中的 tiny-llm 门禁从旧 252/252 快照更新为 RTX 4090 当前 274/274。
- 完成证据摘要补充 2026-11-29 四项 decode 小 kernel 边界融合：add+RMSNorm、Q/K/V bias、paged K/V scatter/gather。
- 明确这些证据是 fused/separate 等价测试与 CUDA Graph 孤立链 microbenchmark，不外推端到端 TPOT。
