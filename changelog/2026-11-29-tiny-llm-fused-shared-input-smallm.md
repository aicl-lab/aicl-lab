# 2026-11-29 tiny-llm 共享输入 small-M 融合

- 同步 tiny-llm fused Q/K/V 与 gate/up small-M projection：M∈{2,4,8} 且契约满足时 fused/separate 输出 bitwise 一致，其他布局保留 fallback。
- RTX 4090：ctest 279/279；24 层不同权重 CUDA Graph 组合链 1.213×；合成大几何 FFI batch graph 3.082196→2.697708 ms/step（1.143×）。不声称真实 GGUF 端到端 TPOT/TTFT。
- portfolio README 门禁刷新为 279/279，并更新 evidence index 的 tiny-llm RTX 4090 证据边界。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-fused-shared-input-smallm.md`。
