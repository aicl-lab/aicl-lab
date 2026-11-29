# 2026-11-29 tiny-llm paged K/V gather 融合

- legacy paged 路径 K/V gather 合并为一次 launch；非法块 id 写零语义不变。
- RTX 4090 kernel pair 0.00566→0.00288 ms；24 层 graph 孤立链 0.04324→0.02116 ms。
- ctest 274/274；未测端到端 TPOT。证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-paged-gather-kv.md`。
