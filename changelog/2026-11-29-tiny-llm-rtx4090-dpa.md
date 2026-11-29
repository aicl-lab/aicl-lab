# 2026-11-29 tiny-llm RTX 4090 paged attention sweep

- direct 单遍短窗口明显快于 legacy，但长窗口略慢；`direct_splitkv=16` 在 visible 512+ 显著更快。
- 32 个单遍 shape 与 480 条 splitkv 等价记录失败 0；kernel-only，不代表 TTFT/TPOT。
- 默认配置未改变；证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-dpa.md`。
