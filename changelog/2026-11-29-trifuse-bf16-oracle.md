# 2026-11-29 trifuse bf16 SGEMM oracle 修正与证据同步

- **根因闭环**：在 RTX 4090 / torch 2.7.1+cu128 / Triton 3.3.1 上逐元素诊断
  `test_sgemm_bf16`。Triton SGEMM 对 `round-to-bf16(fp32 accumulation)` 仅
  1/1536 个元素不同，而 `torch.mm` bf16 对同一参考有 558/1536 个元素不同；
  原失败是后端相关的 torch oracle 选择问题，不是 Triton fp32 accumulator 回归。
- **trifuse 修复**：`tests/test_sgemm.py` 的 bf16 正确性参照改为
  `a.float() @ b.float()` fp32 累加结果；kernel 实现未改。`trifuse` 本地提交
  `77c3c1c test(sgemm): bf16 改用 fp32 累加 oracle` 已包含 testing 决策笔记与
  `CHANGELOG.md`。
- **硬件证据**：在远端 RTX 4090 干净目录中用 `git archive HEAD` 重建，pytest
  **133/133 passed**；rmsnorm_rope 18/18 正确，gated_mlp 8/8 正确。证据包归档到
  `trifuse/docs/performance/results/2026-11-29-rtx4090/`。
- **组织视图同步**：更新 portfolio 项目卡片与 evidence index，不再把 11-06 的
  130/131 当作当前状态；历史报告保持原文不改。

## 验证边界

- benchmark 是单 GPU 单次运行，只作为复测快照，不宣称相对 2026-11-06 的性能变化。
- RTX 5070 Ti 的 2026-11-10 133/133 报告是另一组硬件/toolchain 证据，不与本次
  RTX 4090 证据混用。
