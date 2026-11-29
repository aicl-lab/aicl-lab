# 2026-11-29 trifuse RMSNorm+RoPE pair 展平优化

- `fused_rmsnorm_rope` 将跨 head 的 RoPE pair 展平到同一索引空间，避免 `head_dim=64` 时每个 block 只有 32 条有效 lane。
- RTX 4090 配对 A/B：大 shape `(8,2048,4096)` 从约 346 GB/s 提升到约 915 GB/s 逻辑带宽；完整 pytest 133/133 通过。
- 证据归档在 trifuse `docs/performance/results/2026-11-29-rtx4090-rmsnorm-rope-pairs/`；portfolio 项目卡片与 evidence index 已同步，并保留“逻辑带宽非实测 DRAM traffic”的边界。
