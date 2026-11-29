# 2026-11-29 cuflash WMMA hd128 tile 审计与证据索引治理

- 归档 cuflash forward WMMA head_dim=128 `64×32` large-tile 负证据：1023/1024 non-causal 最高约 9% 收益，但 seq=512 退化 8–10%、seq=1025 causal 退化约 4%，因此不采纳。
- 更新 portfolio 项目卡片、cuflash 完成摘要与 evidence index；明确 compute_D 只代表隔离 kernel，不能外推端到端 backward。
- 顺手纠正 evidence index 归属：cuflash 证据回到 cuflash 行，tiny-llm 最新 kernel/DPA 证据回到 tiny-llm 行，trifuse 行不再承载跨仓证据。
