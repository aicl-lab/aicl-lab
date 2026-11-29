# 2026-11-29 tiny-llm direct+splitkv8 默认配置

- paged decode 默认改为 direct/auto + split-KV=8；显式 legacy 且未设置 split 时仍回退旧单遍语义。
- RTX 4090 kernel sweep 中 direct_splitkv=8 相对 legacy 单遍约 1.37×–4.83×；ctest 275/275。
- split>1 改变归约顺序，不承诺与旧单遍逐位相同；未测端到端 TPOT。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-direct-splitkv8-defaults.md`。
