# 2026-11-29 tiny-llm small-M W8A16 preload 审计负证据

- 同步 tiny-llm small-M W8A16 审计结论：input preload 在热 cache 孤立 kernel 中最高约 1.23×，但 24 层不同权重 CUDA Graph 组合链与合成 FFI batch graph 均无收益，且寄存器占用上升；生产 kernel 保持原样。
- vec4、split-warp、每 warp 多列也不采纳：收益过小、形状依赖或改变浮点归约顺序。
- 顺手修正 portfolio 中 direct/split-KV 默认状态与 277/277 门禁的过时表述。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-smallm-preload-audit.md`。
