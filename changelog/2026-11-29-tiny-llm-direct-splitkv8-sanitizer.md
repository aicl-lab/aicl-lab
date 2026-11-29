# 2026-11-29 tiny-llm direct+splitkv8 sanitizer 与文档时序治理

- tiny-llm 对 direct+splitkv8 默认路径补 targeted compute-sanitizer：racecheck 4/4、0 hazards；memcheck 4/4、0 errors，覆盖 splitkv graph replay 与 FFI batch graph bucket。
- 修正 tiny-llm performance index 与 RTX 4090 DPA 报告的时序表述：5070 Ti 的“默认不翻转”是历史结论；当前默认是 direct/auto + split-KV=8，显式 legacy 仍可单点回退。
- portfolio 项目卡片与 evidence index 同步，仍明确 kernel-only 证据不能外推端到端 TPOT/TTFT。
