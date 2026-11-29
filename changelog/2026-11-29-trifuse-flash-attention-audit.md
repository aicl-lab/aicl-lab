# 2026-11-29 trifuse FlashAttention tile 调优审计

- 在 RTX 4090 上归档 `flash_attention` 与 PyTorch SDPA 的性能边界：Triton 参考实现正确但慢约 1.38×–2.41×。
- tile sweep 显示无跨 shape、head_dim、causal 一致占优配置；较大 tile 在 head_dim=128 下还会超出 sm_89 shared memory 上限。
- 按证据审慎不采纳静态 tile 调优，避免把正确性参考实现复杂化；负证据已写入 trifuse rejected note 与性能归档。
